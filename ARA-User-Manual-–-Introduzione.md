<p align="center">
  <img src="https://ara.open-solutions.it/img/logo.png" alt="ARA — Agent Runtime Architecture" width="220">
</p>

> **Manuale Ufficiale del Framework ARA**
> Versione **1.0 (Draft)** · Java 21 · Open Source Edition

---

# Capitolo 1 — Introduzione ad ARA

## 1.1 Cos'è Agent Runtime Architecture

**ARA (Agent Runtime Architecture)** è un framework Java 21 per la costruzione di agenti autonomi e sistemi multi-agente.

A differenza di altri framework agentici, ARA non è un semplice wrapper intorno a modelli linguistici (LLM), ma un **runtime completo** che integra nativamente:

* **Orchestrazione di agenti** con strategie esecutive configurabili
* **Tool calling** con dispatch parallelo su virtual thread
* **Contratti I/O deterministici** che validano e trasformano input/output senza consumare token
* **Pipeline multi-agente** con routing condizionale e macchine a stati
* **Memoria** — working, episodica, semantica e procedurale
* **Human-in-the-loop** come primitiva di runtime
* **Osservabilità** con tracing OpenTelemetry e logging strutturato

ARA è progettato per **Java 21+** e utilizza i **virtual thread** come modello di concorrenza nativo.

---

### 2. Determinismo prima dell'euristica

I contratti I/O (`AgentContract`) applicano trasformazioni e validazioni in Java puro, prima e dopo ogni chiamata LLM.

Esempi:

* sanificazione dell'input
* truncation
* prompt shaping
* stripping del Markdown
* validazione JSON Schema
* estrazione dei campi

Tutto questo avviene **senza consumare token** ed è **riproducibile a ogni run**.

---

### 3. Java 21 by design

I **virtual thread** sono il modello di concorrenza nativo di ARA, non un'opzione aggiuntiva.

Quando un LLM richiede più tool nella stessa risposta, ARA può effettuare il dispatch **automaticamente in parallelo** utilizzando virtual thread.

Non sono necessari:

* executor configurati manualmente
* thread pool da dimensionare
* meccanismi di scheduling specifici dell'applicazione

---

### 4. Runtime, non toolkit

ARA non è una semplice libreria di utilità.

È un runtime che gestisce:

* sessioni
* memoria
* strategie di esecuzione
* budget
* approvazioni
* tracing
* cancellazione cooperativa
* ciclo di vita degli agenti

L'agente è quindi una **entità di prima classe del runtime**, non un insieme di componenti che l'applicazione deve assemblare manualmente.

---

# Research: sources/bpf-next/drivers/comedi/drivers/ni_labpc_isadma.h

Source group: `group-001206-9454b852226c`
Grouped report: `Docs/researches/groups/group-001206-9454b852226c_research.md`

## `sources/bpf-next/drivers/comedi/drivers/ni_labpc_isadma.h`
Purpose: Build-time interface for the optional Lab-PC ISA DMA support. It exposes real function prototypes when `CONFIG_COMEDI_NI_LABPC_ISADMA` is enabled and no-op inline stubs otherwise.

Important symbols/configuration: The header exports `labpc_init_dma_chan()`, `labpc_free_dma_chan()`, `labpc_setup_dma()`, `labpc_drain_dma()`, and `labpc_handle_dma_status()`. The `#if IS_ENABLED(...)` split keeps callers simple and avoids scattered `#ifdef` blocks in core code.

Dependencies/integration: Included by Lab-PC ISA/common code. It is purely a configuration boundary and ABI shim within the driver family.

Risks/study notes: The stubbed-out API means callers must tolerate DMA support silently disappearing at build time. That pattern is used correctly in the visible sources.

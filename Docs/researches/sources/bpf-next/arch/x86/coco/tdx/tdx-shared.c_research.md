# Research: sources/bpf-next/arch/x86/coco/tdx/tdx-shared.c

Source group: `group-000902-6c4431f823ac`
Grouped report: `Docs/researches/groups/group-000902-6c4431f823ac_research.md`

## `sources/bpf-next/arch/x86/coco/tdx/tdx-shared.c`
Purpose: shared TDX helpers for page acceptance and generic TDVMCALL hypercall execution.

Important symbols/configuration: `try_accept_one()`, `tdx_accept_memory()`, and `__tdx_hypercall()`. `tdx_accept_memory()` tries 1G, then 2M, then 4K accepts for pending private pages; `__tdx_hypercall()` standardizes register exposure and returns the TDVMCALL leaf’s status from `r10`.

Dependencies: `asm/tdx.h`, page-level helpers, and the assembly wrappers from `tdcall.S`.

Integration role: supports private-page readiness after shared->private transitions and provides a single place to handle “hypercall mechanism failed” as fatal.

Risks: acceptance falls back by size but returns `false` on any unhandled failure, leaving higher layers to abort. `__tdx_hypercall()` assumes `__tdcall_saved_ret()` failure is unrecoverable and never returns.

Study notes: pair this with `tdx.c:tdx_enc_status_changed()` to understand TDX page-state transitions end to end.

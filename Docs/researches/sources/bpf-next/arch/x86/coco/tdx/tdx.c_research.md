# Research: sources/bpf-next/arch/x86/coco/tdx/tdx.c

Source group: `group-000902-6c4431f823ac`
Grouped report: `Docs/researches/groups/group-000902-6c4431f823ac_research.md`

## `sources/bpf-next/arch/x86/coco/tdx/tdx.c`
Purpose: main Intel TDX guest runtime: setup, TDCALL/TDVMCALL wrappers, `#VE` emulation, shared/private conversion hooks, kexec cleanup, and boot-time policy changes.

Important symbols/configuration: wrappers (`tdcall()`, `tdg_vm_rd()/wr()`, `tdx_mcall_get_report0()`, `tdx_mcall_extend_rtmr()`, `tdx_hcall_get_quote()`), policy setup (`disable_sept_ve()`, `reduce_unnecessary_ve()`, `tdx_setup()`, `tdx_early_init()`), `#VE` handlers (`tdx_get_ve_info()`, `tdx_handle_virt_exception()`, `handle_mmio()`, `handle_io()`, `handle_cpuid()`), and encrypted-memory hooks (`tdx_enc_status_change_prepare/finish()`, `tdx_kexec_begin()/finish()`).

Dependencies: TDX module ABI from `asm/tdx.h`, x86 platform/paravirt hooks, page-table helpers, and generic encrypted-memory APIs.

Integration role: TDX counterpart to SEV core. It wires TDX into x86 platform ops, handles virtualization exceptions, and coordinates guest/shared memory semantics with the VMM and TDX module.

Risks: page-state mismatch comments are explicit: private mapping to shared page can cause unrecoverable shutdown. `handle_mmio()` only supports kernel MMIO and rejects split-page accesses. `tdx_map_gpa()` trusts VMM retry GPA only after sanity checks and caps no-progress retries.

Study notes: read `tdx_early_init()` first for high-level architecture, then `virt_exception_kernel()` for runtime exception behavior, then the enc-status hooks for memory-conversion semantics.

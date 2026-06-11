# Research: sources/bpf-next/arch/x86/coco/sev/vc-shared.c

Source group: `group-000902-6c4431f823ac`
Grouped report: `Docs/researches/groups/group-000902-6c4431f823ac_research.md`

## `sources/bpf-next/arch/x86/coco/sev/vc-shared.c`
Purpose: shared helper implementation for SEV `#VC` handling, reused by boot/runtime builds, covering opcode validation, I/O exit-info encoding, GHCB hypercalls, CPUID handling, protocol negotiation, and GHCB registration.

Important symbols/configuration: `vc_check_opcode_bytes()`, `vc_init_em_ctxt()/vc_finish_insn()`, string-I/O helpers, `vc_handle_ioio()`, `verify_exception_info()`, `sev_es_ghcb_hv_call()`, SNP-aware CPUID path (`vc_handle_cpuid_snp()`/`vc_handle_cpuid()`), `vc_handle_rdtsc()`, `snp_register_ghcb_early()`, and `sev_es_negotiate_protocol()`.

Dependencies: macros and types from SEV/GHCB headers, optional boot build behavior via `__BOOT_COMPRESSED`, and logging hooks overridden by includers (`sev_printk`, `error`).

Integration role: shared transport/emulation substrate for `vc-handle.c` and early boot code. It also finalizes the GHCB ABI handshake with the hypervisor.

Risks: opcode/exit-code mismatch is treated as unsupported, which protects against bad interception context but can hard-stop boot/runtime. CPUID paths depend on valid xcr0/xss handling and on GHCB validity bits after hypercalls.

Study notes: this file is the best place to learn GHCB wire usage. `sev_es_ghcb_hv_call()` plus `verify_exception_info()` define the basic call/return contract.

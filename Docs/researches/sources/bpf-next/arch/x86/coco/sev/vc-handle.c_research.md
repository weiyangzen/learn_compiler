# Research: sources/bpf-next/arch/x86/coco/sev/vc-handle.c

Source group: `group-000902-6c4431f823ac`
Grouped report: `Docs/researches/groups/group-000902-6c4431f823ac_research.md`

## `sources/bpf-next/arch/x86/coco/sev/vc-handle.c`
Purpose: runtime and early-boot `#VC` exception handling for SEV-ES/SNP, including instruction decode, MMIO/IO/MSR/CPUID emulation, exception reinjection, and user/kernel mode handler entrypoints.

Important symbols/configuration: decode path (`vc_decode_insn()`), safe memory helpers (`vc_read_mem()`, `vc_write_mem()`), MSR special cases (`__vc_handle_msr()` for Secure TSC, Secure AVIC, SVSM CAA), MMIO path (`vc_handle_mmio()` / `vc_do_mmio()`), `vc_handle_exitcode()`, shared raw engine `vc_raw_handle_exception()`, IDT handlers `exc_vmm_communication` for kernel/user, and early handler `handle_vc_boot_ghcb()`.

Dependencies: instruction-decoder helpers from `asm/insn-eval.h`, generic GHCB helpers from `vc-shared.c`, trap handlers (`exc_*`), and per-CPU runtime data from `internal.h`.

Integration role: this is the main SEV exception-emulation engine. It translates intercepted instructions into GHCB hypervisor calls or local emulation and is required for normal operation once `#VC` handling is enabled.

Risks: unsupported or misdecoded exits terminate the guest in kernel mode or SIGBUS user mode. Several paths assume MMIO only from kernel mappings, correct opcode/exit-code pairing, and no unsafe nested faults on VC2/IST stacks.

Study notes: start with `vc_handle_exitcode()` dispatch, then read `vc-shared.c` helpers it depends on. MMIO MOVS handling is intentionally split into read+write to force a resolvable nested `#VC`.

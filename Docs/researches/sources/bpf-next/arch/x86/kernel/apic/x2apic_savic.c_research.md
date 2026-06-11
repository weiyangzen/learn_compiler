# Research: sources/bpf-next/arch/x86/kernel/apic/x2apic_savic.c

Source group: `group-000922-b97fc59e5477`
Grouped report: `Docs/researches/groups/group-000922-b97fc59e5477_research.md`

## `sources/bpf-next/arch/x86/kernel/apic/x2apic_savic.c`
- Purpose: Secure AVIC x2APIC backend for SEV-SNP guests, avoiding intercepted APIC MSR accesses by operating directly on per-vCPU APIC backing pages.
- Important symbols:
  per-CPU `savic_page`;
  `savic_read()` / `savic_write()` emulate register accesses with a mix of direct backing-page access and GHCB-mediated operations;
  `savic_icr_write()` synthesizes self/all/all-but-self/directed IPIs into backing-page state plus GHCB writes;
  `savic_eoi()` distinguishes edge vs level-triggered EOIs using APIC ISR/TMR bitmaps;
  `savic_setup()`/`savic_teardown()` register GPA and toggle `MSR_AMD64_SAVIC_CONTROL`.
- Dependencies: confidential-computing platform checks, SEV/ GHCB helpers, x2APIC definitions, per-CPU allocations, APIC bitmap helpers.
- Integration role: specialized APIC driver for SNP guests with Secure AVIC, overriding read/write/eoi/update_vector semantics while still fitting the common `struct apic` interface.
- Risks/study notes: register handling is offset-sensitive and explicitly validates alignment; some registers are hardware-accelerated, others require GHCB calls; failures terminate the guest via `sev_es_terminate()`, so this path is high-stakes and virtualization-specific.

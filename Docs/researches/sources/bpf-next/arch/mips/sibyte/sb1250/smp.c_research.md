# Research: sources/bpf-next/arch/mips/sibyte/sb1250/smp.c

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/mips/sibyte/sb1250/smp.c`
- Purpose/integration: SMP bring-up and IPI/mailbox support for SB1250 using CFE firmware services and IMR mailbox registers.
- Key symbols/deps: mailbox register arrays, `sb1250_send_ipi_single()`/`sb1250_send_ipi_mask()`, `sb1250_boot_secondary()` via `cfe_cpu_start()`, `sb1250_smp_setup()` via `cfe_cpu_stop()` to discover secondaries, `sb_smp_ops`, and `sb1250_mailbox_interrupt()` decoding `SMP_RESCHEDULE_YOURSELF` / `SMP_CALL_FUNCTION`.
- Risks/study notes: CPU mapping is explicit via `__cpu_number_map`/`__cpu_logical_map`; comments note assumptions around physical CPU 0 as boot CPU. Mailbox payload lives in upper 16 bits of the register.

# Research: sources/bpf-next/arch/powerpc/kernel/mce_power.c

Source group: `group-000821-d521aeff663a`
Grouped report: `Docs/researches/groups/group-000821-d521aeff663a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/mce_power.c`
Purpose: POWER7/8/9/10-specific early machine-check decoding and limited recovery for instruction/data-side errors.

Important symbols/configuration: per-generation `mce_ierror_table[]` and `mce_derror_table[]` map SRR1/DSISR patterns to typed `mce_error_info`; `mce_handle_ierror()` / `mce_handle_derror()` optionally flush SLB/ERAT/TLB state, capture fault addresses, and classify severity/initiator; `mce_handle_ue_error()` attempts recovery through exception-table fixups or platform-specific recovery; entry points `__machine_check_early_realmode_p7/p8/p9/p10()` apply generation-specific quirks before calling common decode.

Dependencies/integration: depends on `mce.c` for event saving, low-level MMU helpers (`__find_linux_pte`, SLB/TLB/ERAT flushes), instruction analysis for deriving load/store EA, PACA nesting state, and optional KVM guest detection.

Risks: runs in early real mode and may race page-table state while translating addresses; several P9/P10 cases need explicit SRR1 reinterpretation because store-related async errors are encoded oddly; recovery is intentionally conservative in guest context.

Study notes: the decode tables are the main content; read them as the hardware contract, then see how the handlers translate table rows into recorded events and attempted recovery.

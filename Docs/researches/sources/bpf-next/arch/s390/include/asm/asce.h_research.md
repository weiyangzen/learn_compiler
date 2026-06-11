# Research: sources/bpf-next/arch/s390/include/asm/asce.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/asce.h`
Purpose/role: toggles control register 1 between user and kernel ASCEs for safe access-control switching. `enable_sacf_uaccess()` and `disable_sacf_uaccess()` are the only interfaces.

Dependencies/integration: uses thread flags, lowcore ASCE fields, control-register load helpers, and IRQ save/restore. Risks/study notes: the API returns the previous primary-ASCE state so callers can restore conditionally; pairing mistakes would leave the wrong address-space control active.

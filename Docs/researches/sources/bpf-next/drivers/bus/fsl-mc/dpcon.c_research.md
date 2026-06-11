# Research: sources/bpf-next/drivers/bus/fsl-mc/dpcon.c

Source group: `group-001076-254c3f45bf81`
Grouped report: `Docs/researches/groups/group-001076-254c3f45bf81_research.md`

## `sources/bpf-next/drivers/bus/fsl-mc/dpcon.c`
- Purpose: Management Complex command wrapper API for DPCON objects.
- Important symbols/config: same open/close/enable/disable/reset/get_attributes pattern as DPBP, plus `dpcon_set_notification()` for DPIO/priority/user-context notification routing.
- Dependencies/integration: same MC command framework; decoded attributes include `qbman_ch_id` and `num_priorities`, showing DPCON’s role as a queue/congestion notification primitive.
- Risks/study notes: also thin marshalling code; `dpcon_set_notification()` is the main behavior-specific call worth following into users.

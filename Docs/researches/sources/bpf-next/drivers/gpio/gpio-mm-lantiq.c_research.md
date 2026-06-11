# Research: sources/bpf-next/drivers/gpio/gpio-mm-lantiq.c

Source group: `group-001311-42bd275c6693`
Grouped report: `Docs/researches/groups/group-001311-42bd275c6693_research.md`

## `sources/bpf-next/drivers/gpio/gpio-mm-lantiq.c`
- Purpose: Output-only GPIO driver using Lantiq EBU-backed external latches, presenting 16 GPIOs whose state is mirrored in a shadow word.
- Important symbols/configuration: `struct ltq_mm`, `shadow`, `ltq_mm_apply()` with `ebu_lock`, EBU bus config constants `LTQ_EBU_BUSCON`/`LTQ_EBU_WP`.
- Dependencies/integration: OF platform driver; MMIO region comes from DT and is programmed into EBU address select register; only `direction_output` and `set` are implemented.
- Risks/study notes: initial DT property `lantiq,shadow` is read after `ltq_mm_save_regs()` already pushes the current shadow to hardware, so the DT-provided initial value is stored but not applied during probe.

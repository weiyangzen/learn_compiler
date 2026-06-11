# Research: sources/bpf-next/arch/mips/sibyte/common/sb_tbprof.c

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/mips/sibyte/common/sb_tbprof.c`
- Purpose/integration: char device driver `sb_tbprof` (major 240) for SiByte ZBbus trace-buffer profiling. It allocates a large vmalloc trace buffer, arms SCD perf counters/trace hardware, exposes `read()` plus ioctls `SBPROF_ZBSTART`, `SBPROF_ZBSTOP`, `SBPROF_ZBWAITFULL`, and registers `/dev/tb` via a class/device.
- Key symbols/deps: global `sbp` state (`open`, waitqueues, mutex, `sbprof_tbbuf`, `tb_enable`, `tb_armed`), inline MIPS asm helpers `zclk_timer_init`/`zclk_get`, IRQ handlers `sbprof_tb_intr` and `sbprof_pc_intr`, SoC-specific interrupt/register macros from `sb1250_*` or `bcm1480_*`, and exported `zbbus_mhz` for `tb_period`.
- Risks/study notes: visible lifecycle bugs/races are important here. `sbprof_tb_release()` rejects release unless `sbp.open == SB_CLOSED`, which contradicts normal open-state teardown. `sbprof_zbprof_stop()` waits for `!tb_armed` before clearing `tb_enable`, while the trace IRQ clears `tb_armed` on shutdown only when `tb_enable` is already false, matching the in-code race comment and suggesting a hang-prone stop path.

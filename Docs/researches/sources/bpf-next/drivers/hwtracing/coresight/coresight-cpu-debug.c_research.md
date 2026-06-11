# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-cpu-debug.c

Source group: `group-001901-0268a5f76424`
Grouped report: `Docs/researches/groups/group-001901-0268a5f76424_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-cpu-debug.c`
- Purpose: Panic-time CPU external debug dump driver. It powers CPU debug domains if possible, samples architectural debug registers like `EDPCSR`, and exposes a debugfs enable switch.
- Important symbols: `struct debug_drvdata` tracks feature presence and sampled register values; `debug_force_cpu_powered_up()` manipulates `EDPRCR`; `debug_read_regs()` samples registers safely; `debug_adjust_pc()` reconstructs a usable PC; `debug_notifier_call()` dumps all CPUs on panic.
- Dependencies: per-CPU storage, AMBA/platform probing, `coresight_get_cpu()`, runtime PM, panic notifier chain, debugfs, and CoreSight clock helper.
- Integration role: separate from trace path control; it is a stand-alone support driver for CPU debug blocks identified by AMBA or ACPI.
- Risks/study notes: sampling is best-effort and can fail if power-up requests fail or OS double-lock is asserted; on 32-bit systems PC adjustment depends on architecture-defined offset bits and may still be implementation-defined for misaligned ARM-state samples.

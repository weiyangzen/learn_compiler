# Research: sources/bpf-next/tools/testing/selftests/riscv/hwprobe/cbo.c

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/riscv/hwprobe/cbo.c`
Purpose: validates hwprobe reporting and execution behavior for cache-block operations/extensions (`Zicbom`, `Zicboz`, `Zicbop`) and privileged `cbo.inval`.

Important symbols/configuration: instruction encoders `MK_CBO` and `MK_PREFETCH`, fault-skipping `fault_handler()`, and test registry `tests[]` with dynamic enablement. Command-line options `-m`/`-z` force SIGILL-based expectations for absent extensions.

Dependencies/integration: depends on `riscv_hwprobe()`, `sched_getaffinity()`, signal handlers, and RISC-V instruction encoding knowledge. Uses `cpu_set_t` to scope hwprobe queries and enforce consistent extension presence across selected harts.

Risks: inline instruction encodings are architecture- and endianness-sensitive. `fault_handler()` mutates PC by 4 bytes, assuming fixed-width faulting instructions.

Study notes: the file carefully distinguishes “extension absent everywhere in selected CPUs” from “mixed presence across CPUs”, treating the latter as a harness misconfiguration.

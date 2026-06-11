# Research: sources/bpf-next/tools/testing/selftests/riscv/hwprobe/hwprobe.h

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/riscv/hwprobe/hwprobe.h`
Purpose: declares the `riscv_hwprobe()` syscall wrapper and supplies an endian helper used by instruction-encoding tests.

Important symbols/configuration: `le32_bswap()` macro, plus the `riscv_hwprobe(...)` prototype. Includes `<asm/hwprobe.h>` for key/value definitions.

Dependencies/integration: shared across all visible hwprobe/vector helper sources.

Risks: none significant; it is a thin declaration layer.

Study notes: this header exists mainly to decouple tests from libc support level.

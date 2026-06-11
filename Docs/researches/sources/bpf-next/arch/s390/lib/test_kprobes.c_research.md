# Research: sources/bpf-next/arch/s390/lib/test_kprobes.c

Source group: `group-000873-bb6fb12a00f1`
Grouped report: `Docs/researches/groups/group-000873-bb6fb12a00f1_research.md`

## `sources/bpf-next/arch/s390/lib/test_kprobes.c`
- Purpose: KUnit tests validating that invalid kprobe offsets are rejected on s390.
- Important symbols: `setup_kprobe()`, `test_kprobe_offset()`, four test cases covering odd alignment and mid-instruction offsets, and the `kprobes_test_s390` suite.
- Dependencies: KUnit, kprobes, and symbol/offset fixtures declared in `test_kprobes.h`/`test_kprobes_asm.S`.
- Integration role: regression coverage for architecture-specific probe placement rules enforced in `probes.c`.
- Risks: only validates registration success/failure, not runtime single-step/fixup behavior.
- Study notes: each test first registers at offset 0 successfully, then expects `-EINVAL` at the problematic offset.

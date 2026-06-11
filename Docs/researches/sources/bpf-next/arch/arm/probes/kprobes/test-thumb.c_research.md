# Research: sources/bpf-next/arch/arm/probes/kprobes/test-thumb.c

Source group: `group-000718-380f1359265a`
Grouped report: `Docs/researches/groups/group-000718-380f1359265a_research.md`

## `sources/bpf-next/arch/arm/probes/kprobes/test-thumb.c`
- Purpose: Thumb-16 and Thumb-32 test corpus for decode/emulation/IT-block/interworking behavior.
- Important symbols: `kprobe_thumb16_test_cases()`, `kprobe_thumb32_test_cases()`, helper macros like `DONT_TEST_IN_ITBLOCK`, `CONDITION_INSTRUCTIONS`, `TEST_ITBLOCK`, `TEST_THUMB_TO_ARM_INTERWORK_P`.
- Dependencies: `test-core.h` macros, Thumb opcode helpers, and build-time architecture/version guards.
- Integration role: Thumb counterpart to `test-arm.c`; exercises both narrow and wide instruction backends, explicit IT-state behavior, Thumb↔ARM interworking, and many unsupported encodings.
- Risks: Thumb tests are especially sensitive to alignment, width, PC bias, and ITSTATE encoding; many cases rely on carefully placed inline data and local labels.
- Study notes: the file doubles as a support matrix for Thumb kprobes, including which instructions are intentionally unsupported despite existing architecturally.

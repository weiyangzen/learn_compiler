# Research: sources/bpf-next/arch/arm/probes/kprobes/test-arm.c

Source group: `group-000718-380f1359265a`
Grouped report: `Docs/researches/groups/group-000718-380f1359265a_research.md`

## `sources/bpf-next/arch/arm/probes/kprobes/test-arm.c`
- Purpose: ARM-state instruction test corpus for decode/emulation coverage.
- Important symbols: `kprobe_arm_test_cases()` and many macro-generated case groups covering data processing, loads/stores, multiplies, branches, coprocessor rejection, interworking, and unsupported encodings.
- Dependencies: entirely built on `test-core.h` macros and shared test harness behavior; also uses arch/version preprocessor guards to tailor expected support.
- Integration role: drives `run_test_cases()` in `test-core.c` against the ARM decode table, both for functional equivalence and coverage completeness.
- Risks: test intent is encoded in macros and inline assembly strings, so failures can be hard to localize; architecture guards mean coverage expectations differ by build target.
- Study notes: useful as executable documentation of what the ARM backend intentionally supports, rejects, or marks architecture-dependent.

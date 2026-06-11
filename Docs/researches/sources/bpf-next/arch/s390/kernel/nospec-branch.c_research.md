# Research: sources/bpf-next/arch/s390/kernel/nospec-branch.c

Source group: `group-000868-343971c70d63`
Grouped report: `Docs/researches/groups/group-000868-343971c70d63_research.md`

## `sources/bpf-next/arch/s390/kernel/nospec-branch.c`
Purpose: manages Spectre v2 branch-mitigation mode selection on s390 and optionally rewrites expoline call/return thunks back to direct branches.

Important symbols/configuration: globals `nobp` and under `CONFIG_EXPOLINE`, `nospec_disable`; early params `nobp`, `nospec`, `nospectre_v2`, `spectre_v2`; `nospec_auto_detect()` chooses between etokens, expolines, or limited branch prediction; `nospec_revert()` patches thunk-based branches in-place.

Dependencies: facility bits `82` and `156`, CPU mitigation global policy, `s390_kernel_write` for branch rewriting, boot-time early-param parsing.

Integration role: influences module finalization and boot-time patching via exported `nospec_revert()` and `nospec_init_branches()`; status is later surfaced by `nospec-sysfs.c`.

Risks: mitigation mode depends on compile-time support (`CC_USING_EXPOLINE`, config options) plus runtime facilities; `__nospec_revert()` pattern-matches instruction streams, so it assumes known thunk shapes.

Study notes: the important distinction is between hardware etokens, expoline software trampolines, and `nobp` limited branch prediction.

# Research: sources/bpf-next/kernel/livepatch/Kconfig

Source group: `group-003918-0971a66dd1ff`
Grouped report: `Docs/researches/groups/group-003918-0971a66dd1ff_research.md`

## `sources/bpf-next/kernel/livepatch/Kconfig`
Purpose: Kconfig surface for kernel live patching and optional klp-build support.

Important symbols/configuration:
- `HAVE_LIVEPATCH`: arch capability flag.
- `LIVEPATCH`: user-visible feature, depends on dynamic ftrace-with-regs/args, modules, sysfs, `KALLSYMS_ALL`, `HAVE_LIVEPATCH`, and forbids `TRIM_UNUSED_KSYMS`.
- `HAVE_KLP_BUILD`: arch capability for klp-build.
- `KLP_BUILD`: auto-enabled when `LIVEPATCH && HAVE_KLP_BUILD`, selects `OBJTOOL`.

Dependencies:
- Livepatch is tightly coupled to ftrace-based redirection, module support, sysfs exposure, and full symbol retention.

Integration role:
- Governs whether the `kernel/livepatch` objects are built and whether build-time livepatch tooling support is enabled.

Risks:
- `!TRIM_UNUSED_KSYMS` is a hard constraint; symbol trimming would break runtime patch targeting.
- Architecture support is split between runtime livepatch ability and klp-build tooling support.

Study notes:
- This file defines only enablement policy; runtime behavior lives in the compiled livepatch objects.

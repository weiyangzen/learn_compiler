# Research: sources/bpf-next/tools/power/acpi/Makefile

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/power/acpi/Makefile`
Purpose: top-level build dispatcher for ACPI user tools under `tools/power/acpi`.

Important symbols/configuration: `.NOTPARALLEL` forces serialized sub-builds; `all/clean/install/uninstall` recurse into `acpidbg`, `acpidump`, `ec`, and `pfrut` via `$(call descend,tools/$@,...)`.

Dependencies: shared rules/macros from `../../scripts/Makefile.include`.

Integration role: umbrella entrypoint tying several independently-built utilities into the kernel tools tree.

Risks/study notes: serialization may hide latent parallel-build issues but reduces build speed; correctness depends on `Makefile.include`’s `descend` helper.

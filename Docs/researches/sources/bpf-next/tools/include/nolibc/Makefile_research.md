# Research: sources/bpf-next/tools/include/nolibc/Makefile

Source group: `group-004420-ce0109cfa5ce`
Grouped report: `Docs/researches/groups/group-004420-ce0109cfa5ce_research.md`

## `sources/bpf-next/tools/include/nolibc/Makefile`
Purpose: installs and validates the standalone nolibc header sysroot for multiple architectures.

Important symbols/configuration: `architectures`, `arch_files`, `all_files`, `headers`, `headers_standalone`, `headers_check`, `clean`; `ARCH` defaults from `scripts/subarch.include`, `OUTPUT` defaults to current directory.

Dependencies/integration: includes `../../scripts/Makefile.include`; `headers_check` compiles each header twice with `-nostdinc` and installed kernel headers to catch self-inclusion/idempotence issues.

Risks/study notes: header packaging is multi-arch by copy, not generation. `stdio.h` is explicitly included in `all_files`; `headers_check` excludes only `crt.h` and `std.h`.

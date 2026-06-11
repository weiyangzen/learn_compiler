# Research: sources/bpf-next/include/acpi/platform/acenv.h

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/acpi/platform/acenv.h`
- Purpose: top-level ACPICA environment-selection header that maps build mode, compiler, OS, and library assumptions into a consistent configuration surface.
- Important symbols: application/debug/library mode defines, inclusion dispatch to compiler/OS headers (`acgcc.h`, `aclinux.h`, etc.), default fallbacks for mutex type, calling conventions, global lock helpers, C library usage, and `ACPI_FILE` abstraction.
- Dependencies/integration: this is the root of ACPICA platform configuration; it decides which lower-level headers define types like `ACPI_MACHINE_WIDTH`, allocation behavior, and prototype overrides.
- Risks/study notes: behavior changes substantially based on preprocessor environment, so debugging ACPICA build issues usually starts here. The `#error Unknown target environment` branch means portability depends on maintaining these include matrices.

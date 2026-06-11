# Research: sources/bpf-next/tools/power/acpi/common/getopt.c

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/power/acpi/common/getopt.c`
Purpose: ACPICA-local getopt implementation with extra option forms not provided by standard `getopt(3)`.

Important symbols/configuration: globals mirror libc-style parser state (`acpi_gbl_optind`, `acpi_gbl_optarg`, `acpi_gbl_opterr`) plus `acpi_gbl_sub_opt_char`; option suffixes have ACPICA semantics: `:` required arg, `+` optional arg, `^` optional single-char suboption, `|` required single-char suboption.

Dependencies: ACPICA headers and libc string functions.

Integration role: command-line parsing backend for tools like `acpidump`, enabling ACPICA’s historical `-v^`/suboption patterns.

Risks/study notes: state is global and non-reentrant; optional-argument behavior is not POSIX-compatible and can greedily consume the next argv element; `current_char_ptr` makes clustered short options work but complicates reasoning about parser state.

# Research: sources/bpf-next/scripts/checkversion.pl

Source group: `group-004184-1744bc0b8453`
Grouped report: `Docs/researches/groups/group-004184-1744bc0b8453_research.md`

## `sources/bpf-next/scripts/checkversion.pl`
- Purpose: scans source files for version macros from `<linux/version.h>` and reports missing includes or unnecessary includes.
- Important symbols/config: tracks `fInComment`, `fInString`, `fUseVersion`, and `iLinuxVersion`; recognizes both `#include "linux/version.h"` and `#include <linux/version.h>`.
- Dependencies/integration: pure text scanner over filenames from `@ARGV`; skips generated/UAPI version headers explicitly.
- Risks: comment/string stripping is simple stateful parsing and may mis-handle unusual preprocessor constructs; it only looks for a fixed set of version macros.
- Study notes: emits “need linux/version.h” when macros are used without the include, and “not needed” when the include exists but usage was not found.

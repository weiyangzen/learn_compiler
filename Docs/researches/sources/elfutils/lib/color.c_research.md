# Research: sources/elfutils/lib/color.c

Source group: `group-004707-20718ec96a3a`
Grouped report: `Docs/researches/groups/group-004707-20718ec96a3a_research.md`

## `sources/elfutils/lib/color.c`
- **Purpose:** Implements shared `--color[=WHEN]` argument parsing and color-style initialization for elfutils tools.
- **Important symbols/configuration:** Exposes `color_argp`; tracks global `color_mode`; fills global escape-sequence strings like `color_address`, `color_mnemonic`, and operand/style variants. `ELFUTILS_COLORS` is parsed as colon-separated `name=value` pairs and translated to ANSI escape sequences via `xasprintf`.
- **Dependencies/integration:** Uses `argp`, `system.h`, `libeu.h`, and `color.h`. This is library-style shared CLI support rather than a standalone program.
- **Behavioral notes:** `--color=auto` resolves immediately using `isatty(STDOUT_FILENO)`. Invalid values print a formatted error plus `argp_help()` and then `exit(EXIT_FAILURE)`.
- **Risks/study notes:** Global mutable strings are process-wide and effectively one-shot initialized; allocated color strings are not freed here. Parsing is strict and hard-fails, so callers inherit that CLI behavior automatically.

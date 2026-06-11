# Research: sources/bpf-next/scripts/kconfig/conf.c

Source group: `group-004188-4070d1a51504`
Grouped report: `Docs/researches/groups/group-004188-4070d1a51504_research.md`

## `sources/bpf-next/scripts/kconfig/conf.c`
Purpose: command-line Kconfig frontend implementing oldconfig/defconfig/randconfig/syncconfig and related modes. Important areas are the `enum input_mode`, interactive prompts (`conf_sym`, `conf_string`, `conf_choice`), randomization helpers (`set_randconfig_seed`, `randomize_choice_values`, `conf_set_all_new_symbols`), and the main control flow that parses Kconfig, loads seed configs, resolves symbols, and writes outputs. Dependencies are `internal.h` and `lkc.h`, which provide the menu/symbol/expression engine beneath this UI. Integration role: this is the non-graphical frontend that top-level `make *config` targets execute. Risks/study notes: many paths rely on global mutable state (`rootEntry`, `line`, `input_mode`), stdin/stdout TTY behavior changes prompting, and choice/random logic mutates priority ordering via linked-list moves.

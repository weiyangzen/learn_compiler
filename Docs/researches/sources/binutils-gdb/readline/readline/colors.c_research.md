# Research: sources/binutils-gdb/readline/readline/colors.c

Source group: `group-000586-7776d4c3576d`
Grouped report: `Docs/researches/groups/group-000586-7776d4c3576d_research.md`

## `sources/binutils-gdb/readline/readline/colors.c`
- Purpose: emits ANSI/color indicator sequences for completion listings, based on file type and extension rules derived elsewhere from `LS_COLORS`.
- Important symbols: `_rl_put_indicator`, `_rl_set_normal_color`, `_rl_print_prefix_color`, `_rl_print_color_indicator`, `_rl_prep_non_filename_text`, `_rl_color_ext_list`, and `RL_COLOR_PREFIX_EXTENSION`.
- File classification: uses `stat`/`lstat` and mode bits to map paths onto `enum indicator_no` values like `C_DIR`, `C_EXEC`, `C_LINK`, `C_MISSING`, plus suffix-based overrides from `_rl_color_ext_list`.
- Dependencies: compiled only with `COLOR_SUPPORT`; depends on `colors.h`, `readline.h`, `rldefs.h`, `posixstat.h`, `rl_outstream`, and optional `rl_filename_stat_hook`.
- Integration role: called by completion display code to color filenames and optionally highlight the common completion prefix.
- Risks: return convention is inverted from usual C booleans (`0` means a color sequence was printed); capability coloring is visibly stubbed out with `&& 0`; extension lookup is linear; behavior for symlinks depends on indicator contents such as `C_LINK == "target"`; memory deallocation uses `free(filename)` rather than `xfree`.
- Study notes: `_rl_print_color_indicator` is the main decision routine; `restore_default_color`/`_rl_prep_non_filename_text` show how readline resets terminal attributes around colored filename output.

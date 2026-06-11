# Research: sources/binutils-gdb/contrib/check_GNU_style.py

Source group: `group-000168-c278e6d0c953`
Grouped report: `Docs/researches/groups/group-000168-c278e6d0c953_research.md`

## `sources/binutils-gdb/contrib/check_GNU_style.py`
- Purpose: thin CLI entrypoint for GNU style checking on a patch file or stdin.
- Important symbols/configuration: `argparse` options `file` and `--format` with `stdio`/`quickfix`; `main()` dispatches to `check_GNU_style_file`.
- Dependencies: standard library plus `check_GNU_style_lib.check_GNU_style_file`.
- Integration role: user-facing wrapper around the library so contributors can run style checks from scripts or editors.
- Risks: minimal error handling beyond argument parsing; file open uses `newline='\n'`, assuming diff input is newline-normalized.
- Study notes: nearly all logic lives in the companion library; this file only defines invocation shape.

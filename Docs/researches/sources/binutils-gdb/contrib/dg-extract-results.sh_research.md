# Research: sources/binutils-gdb/contrib/dg-extract-results.sh

Source group: `group-000168-c278e6d0c953`
Grouped report: `Docs/researches/groups/group-000168-c278e6d0c953_research.md`

## `sources/binutils-gdb/contrib/dg-extract-results.sh`
- Purpose: older shell/AWK implementation of DejaGnu result extraction/merging, with a preference to exec the Python rewrite when available.
- Important symbols/configuration: `MODE=sum|log`, `TOOL`, `VARIANTS`, secure temp dir creation, `GREP` capability check for `--text`, and generated AWK programs (`acats.awk`, `variants.awk`, `guts.awk`, `sums.awk`, `total.awk`).
- Dependencies: shell environment plus `python3/python/python2`, `awk`, `grep`, `sort`, `head`, `tail`, `mktemp`, `sed`, `cat`, `expr`.
- Integration role: compatibility layer for environments that still invoke the historic script name. If Python is unavailable, it performs the full merge pipeline itself using temp files and AWK reducers.
- Risks: mutates input files when `grep --text` is unavailable by rewriting them through `cat -v`; heavy reliance on tool-specific text layout and shell quoting; more fragile and harder to maintain than the Python version.
- Study notes: compare with `dg-extract-results.py` to understand intent versus legacy implementation details. The shell version makes the merge algorithm explicit through its temporary per-`*.exp` lists and counter-aggregation passes.

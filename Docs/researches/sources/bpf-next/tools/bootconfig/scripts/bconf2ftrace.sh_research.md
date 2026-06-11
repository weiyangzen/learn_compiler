# Research: sources/bpf-next/tools/bootconfig/scripts/bconf2ftrace.sh

Source group: `group-004415-670c3ad71113`
Grouped report: `Docs/researches/groups/group-004415-670c3ad71113_research.md`

## `sources/bpf-next/tools/bootconfig/scripts/bconf2ftrace.sh`
- Purpose: translates a bootconfig file into live `tracefs`/`debugfs` writes so boot-time ftrace configuration can be tested interactively.
- Important symbols/functions: `run_cmd()` optionally echoes-only or actually `eval`s writes; `set_value_of()` and `set_array_of()` map bootconfig keys to tracefs files; histogram builders (`print_one_histogram`, `print_hist_actions`, `setup_histograms`) serialize bootconfig histogram trees into ftrace trigger syntax.
- Dependencies: sources `ftrace.sh` for optional initialization and `xbc.sh` for parsing via the `bootconfig -l` output; relies on mounted `tracefs` or `debugfs/tracing`, root privileges for `--apply`, and many tracefs control files.
- Integration role: bridge from declarative bootconfig syntax to runtime tracing state, useful for validating configs before embedding them into initrd.
- Risks/study notes: extensive use of unquoted shell expansions and `eval` means values containing shell metacharacters or spaces can misbehave; correctness depends on exact bootconfig flattened key layout produced by `bootconfig -l`; root escalation path re-execs via `sudo` with positional arguments reconstructed manually.

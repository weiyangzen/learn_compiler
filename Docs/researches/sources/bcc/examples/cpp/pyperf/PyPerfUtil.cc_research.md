# Research: sources/bcc/examples/cpp/pyperf/PyPerfUtil.cc

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/cpp/pyperf/PyPerfUtil.cc`
- Purpose: orchestrates pyperf lifecycle: compile/load BPF, discover Python processes, populate per-PID metadata, poll samples, and symbolize Python frame IDs.
- Key symbols/config: compile flags (`-DNUM_CPUS`, `-D__SYMBOLS_SIZE__`, `-DPYTHON_STACK_PROG_IDX`), fixed table/function names (`pid_config`, `progs`, `events`, `on_event`, `read_python_stack`), and hard-coded Python target `libpython3.6`.
- Integration/risk/study notes: depends on BCC C++ APIs plus `bcc_elf`, `bcc_proc`, `bcc_syms`; process discovery walks `/proc`, module scanning finds `libpython3.6`, ELF symbol lookup resolves `autoTLSkey`, `_PyThreadState_Current`, `gil_locked`, `gil_last_holder`; this is intentionally version-specific and brittle, and the logging lines in `tryTargetPid()` print `current_state_addr` even for other symbols, which looks like a copy/paste bug in diagnostics only.

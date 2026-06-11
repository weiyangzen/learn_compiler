# Research: sources/bpftrace/src/symbols/user.cpp

Source group: `group-004697-d56c186fcc51`
Grouped report: `Docs/researches/groups/group-004697-d56c186fcc51_research.md`

## `sources/bpftrace/src/symbols/user.cpp`
Purpose: user-space symbol and USDT discovery over binaries and process mappings. Important symbols: callback `add_symbol`, cache-populating helpers `read_probes_for_pid` and `read_probes_for_path`, and query methods for function symbols and USDT probes by pid/path/all pids. Dependencies: bcc ELF symbol iteration, `make_usdt_probe_enumerator`, and utility functions like `util::get_mapped_paths_for_pid` / `get_all_running_pids`. Integration role: complements `kernel.cpp` by providing process/binary-side probe metadata to bpftrace. Risks/study notes: path scanning is best-effort for pid-wide discovery and suppresses many per-path errors; symbols and USDTs are cached separately even though both require ELF parsing, and comments acknowledge duplicated work.

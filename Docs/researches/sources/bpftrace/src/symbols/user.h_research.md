# Research: sources/bpftrace/src/symbols/user.h

Source group: `group-004697-d56c186fcc51`
Grouped report: `Docs/researches/groups/group-004697-d56c186fcc51_research.md`

## `sources/bpftrace/src/symbols/user.h`
Purpose: public interface for user-space symbol/USDT queries and concrete caching implementation. Important symbols: aliases `FunctionSet`, `USDTSet`, `BinaryUSDTMap`, `BinaryFuncMap`; abstract `UserInfo`; concrete `UserInfoImpl` with mutable caches `pid_to_paths_`, `path_to_symbols_`, `path_to_usdt_`. Dependencies: `elf_parser.h`, `util/result.h`, STL containers. Integration role: lets higher layers ask for per-pid or per-binary symbols/probes without binding to direct file I/O. Risks/study notes: mutable caches imply non-const internal state despite const query methods; no locking is visible, so thread-safety should not be assumed.

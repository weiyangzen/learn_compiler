# Research: sources/bpftrace/src/ast/passes/link.cpp

Source group: `group-004689-a486bbd62612`
Grouped report: `Docs/researches/groups/group-004689-a486bbd62612_research.md`

## `sources/bpftrace/src/ast/passes/link.cpp`
- Purpose: final object-link stage that combines the just-emitted BPF object with any imported external object files.
- Important symbols: `CreateExternObjectPass()` converts resolved imported objects into `BpfExternObjects`; `CreateLinkPass()` short-circuits when there are no extern objects, otherwise writes temp files, uses `bpf_linker__new/add_file/finalize`, then reloads linked bytes into `BpfBytecode`.
- Dependencies/integration: depends on `BpfObject` from codegen/object emission, `Imports` object paths, `util::TempDir`, libbpf’s linker API, and `scopeguard` for cleanup.
- Risks/study notes: error reporting uses `errno` even though libbpf calls also return explicit status codes, so diagnostics may be lossy or misleading. The implementation is disk-backed rather than in-memory, which is simpler but adds temp-file I/O and filesystem failure modes.

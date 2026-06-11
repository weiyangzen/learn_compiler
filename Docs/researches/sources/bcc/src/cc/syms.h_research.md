# Research: sources/bcc/src/cc/syms.h

Source group: `group-000074-152b87be3ebd`
Grouped report: `Docs/researches/groups/group-000074-152b87be3ebd_research.md`

## `sources/bcc/src/cc/syms.h`
- Purpose: declarations for process/kernel/build-id symbol resolution infrastructure.
- Important symbols: `ProcStat`, abstract `SymbolCache`, concrete `KSyms`, `ProcSyms`, `BuildSyms`, plus nested `ModulePath`, `Module`, and symbol/range metadata structs.
- Dependencies/config: depends on proc helpers (`bcc_proc.h`), symbol ABI (`bcc_syms.h`), and `file_desc.h`; tracks mount namespace/root FD to resolve symbols even after process exit.
- Integration role: foundation for address-to-symbol and symbol-to-address resolution used by USDT, stack traces, uprobes, and tooling.
- Risks/study notes: header exposes a lot of policy and cached state without implementation here; namespace/root handling and lazy symbol loading are the key areas to study in implementation files.

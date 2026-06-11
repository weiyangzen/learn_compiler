# Research: sources/bcc/src/cc/frontends/clang/loader.h

Source group: `group-000073-8fa11a25c3da`
Grouped report: `Docs/researches/groups/group-000073-8fa11a25c3da_research.md`

## `sources/bcc/src/cc/frontends/clang/loader.h`
Purpose: declares `FuncInfo`, `ProgFuncInfo`, and `ClangLoader`. Important symbols include stored per-function rewritten/original source in `FuncInfo`, optional-return lookup APIs in `ProgFuncInfo`, and `ClangLoader::parse()`/`do_compile()` plus remapped include helpers. Dependencies are Clang `CompilerInvocation`, `table_storage.h`, and the vendored experimental `optional`. Integration role: public interface for the BCC Clang frontend pipeline. Risk: API exposes mutable references through `optional<FuncInfo &>`, which is efficient but makes lifetime assumptions important.

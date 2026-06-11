# Research: sources/bcc/src/cc/usdt/usdt_args.cc

Source group: `group-000074-152b87be3ebd`
Grouped report: `Docs/researches/groups/group-000074-152b87be3ebd_research.md`

## `sources/bcc/src/cc/usdt/usdt_args.cc`
- Purpose: implements `Argument` codegen helpers and architecture-specific parsers for USDT argument format strings.
- Important symbols: `Argument::ctype[_name]()`, `get_global_address()`, `assign_to_local()`, parser families for `aarch64`, `loongarch64`, `powerpc64`, `s390x`, `riscv64`, `x64`, and x64 register normalization table.
- Dependencies/config: uses regex heavily on non-x64 arches, symbol lookup via `ProcSyms`/`bcc_resolve_symname`, and emits `bpf_probe_read_user()`-based snippets.
- Integration role: converts parsed probe operands into inline helper code consumed by `Probe::usdt_getarg()`.
- Risks: parser correctness is architecture-critical and format-string-sensitive. x86 SIMD args are stubbed to zero. `assign_to_local()` only handles a subset of modeled cases, especially for symbol-relative dereferences.

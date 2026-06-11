# Research: sources/bpf-next/tools/bpf/bpftool/json_writer.h

Source group: `group-004416-f0bda6c0f992`
Grouped report: `Docs/researches/groups/group-004416-f0bda6c0f992_research.md`

## `sources/bpf-next/tools/bpf/bpftool/json_writer.h`
- Purpose: public interface for the lightweight JSON writer used across bpftool.
- Important symbols: opaque `json_writer_t`, lifecycle APIs, primitive emitters, combined `*_field` helpers, collection open/close functions, and `jsonw_err_handler_fn` typedef.
- Dependencies: `linux/compiler.h` for `__printf` annotations and standard varargs/stdint/stdio headers.
- Integration role: shared contract for every command that emits JSON.
- Risks: header declares `jsonw_float()` and `jsonw_float_field()`, but the `.c` file compiles those only under `#ifdef notused`; that mismatch is harmless only if no translation unit references them in the current build.
- Study notes: the API is intentionally stateful and stream-oriented rather than building DOM-like objects.

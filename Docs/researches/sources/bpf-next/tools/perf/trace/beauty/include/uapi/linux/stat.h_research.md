# Research: sources/bpf-next/tools/perf/trace/beauty/include/uapi/linux/stat.h

Source group: `group-004542-5cd9263853a9`
Grouped report: `Docs/researches/groups/group-004542-5cd9263853a9_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/include/uapi/linux/stat.h`
- Purpose: provides file mode macros and the modern `statx` ABI, including timestamps, request/result masks, and file attribute bits.
- Important symbols/configuration: classic `S_IF*`, `S_IS*`, and permission bits when glibc does not provide them; `struct statx_timestamp`; `struct statx`; request bits `STATX_*`; returned attribute bits `STATX_ATTR_*`.
- Dependencies: includes `linux/types.h`; conditionally defines mode macros depending on kernel/glibc context.
- Integration role: used by syscall decoders and userspace for interpreting `statx` results and fallback mode constants; in perf beautification, it maps masks and attribute bits to symbolic names.
- Risks: `statx` is explicitly partial-result based, so callers and decoders must distinguish requested, supported, and returned fields. Some fields are newer extensions, and `STATX_ALL` is deprecated compatibility shorthand.
- Study notes: the core mental model is request mask vs returned `stx_mask`; comments clearly spell out when fabricated compatibility values may appear.

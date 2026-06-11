# Research: sources/bpf-next/tools/net/ynl/ynltool/json_writer.h

Source group: `group-004433-8f196c397bfb`
Grouped report: `Docs/researches/groups/group-004433-8f196c397bfb_research.md`

## `sources/bpf-next/tools/net/ynl/ynltool/json_writer.h`
- Purpose: public interface for the streaming JSON writer.
- Important symbols: opaque `json_writer_t`, constructors/destructor, pretty/reset controls, primitive emitters, field helpers, container functions, and printf-format annotations for vararg safety.
- Dependencies: standard C headers and consumers like `main.c`, `page-pool.c`, `qstats.c`.
- Integration role: isolates JSON output mechanics from command implementations.
- Risks/study notes: defines but does not use `jsonw_err_handler_fn`; no explicit thread-safety or error-propagation contract is exposed.

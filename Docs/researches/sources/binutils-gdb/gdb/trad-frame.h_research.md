# Research: sources/binutils-gdb/gdb/trad-frame.h

Source group: `group-000396-29a7bdaa25fe`
Grouped report: `Docs/researches/groups/group-000396-29a7bdaa25fe_research.md`

## `sources/binutils-gdb/gdb/trad-frame.h`
Declares the public interface and data model for traditional unwind caches. The central type is `trad_frame_saved_reg`, which encodes one saved register as `UNKNOWN`, `VALUE`, `REALREG`, `ADDR`, or `VALUE_BYTES`; setters/getters enforce the active kind with `gdb_assert`, and `set_value_bytes` copies byte payloads into frame obstack storage. This header is the contract used by architecture unwinders to describe callee-save locations before generic code turns them into `value` objects. Risk points are union lifetime discipline, the trivially-constructible expectation used by the `.c` file, and the default “saved in same-numbered real register” initialization semantics that may mask missing unwind descriptions during debugging.

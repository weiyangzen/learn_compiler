# Research: sources/binutils-gdb/gdb/frame-unwind.h

Source group: `group-000307-e21aaf48127f`
Grouped report: `Docs/researches/groups/group-000307-e21aaf48127f_research.md`

## `sources/binutils-gdb/gdb/frame-unwind.h`
- Purpose: public interface for building frame unwinders and representing unwinder behavior.
- Key symbols: callback typedefs for sniffing, stop reason, frame ID, previous register, cache deallocation, previous architecture; `frame_unwind_class`; abstract class `frame_unwind`; compatibility wrapper `frame_unwind_legacy`; helper constructors `frame_unwind_got_*`.
- Dependencies: `frame.h`, `value`, `gdbarch`, `frame_data`.
- Integration role: architecture code, debug-info unwinders, and extension unwinders implement/instantiate these APIs to plug into the frame system.
- Risk/study note: `m_enabled` is mutable and runtime-toggled; selection logic depends on callers honoring sniff/cache rules documented here, especially not initializing cache on non-match.

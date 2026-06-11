# Research: sources/binutils-gdb/sim/ppc/basics.h

Source group: `group-000635-96547bab9808`
Grouped report: `Docs/researches/groups/group-000635-96547bab9808_research.md`

## `sources/binutils-gdb/sim/ppc/basics.h`
Foundational PSIM header that establishes opaque core simulator types (`cpu`, `psim`, `device`, etc.), common enums for transfer mode, stop reason, object lifetime, and port direction, then pulls in the base configuration and utility headers. Dependencies include `defs.h`, `std-config.h`, `inline.h`, stdlib/stdio/stdarg, callbacks, debug utilities, word/bit helpers, and endian support. Its integration role is to be the common precompiled vocabulary for most PPC simulator modules. There is little behavior here, but many downstream APIs assume these typedefs and enums exactly.

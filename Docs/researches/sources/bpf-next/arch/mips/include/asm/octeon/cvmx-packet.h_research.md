# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-packet.h

Source group: `group-000779-6e59a1f23710`
Grouped report: `Docs/researches/groups/group-000779-6e59a1f23710_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-packet.h`
- Purpose: defines the Octeon packet/buffer pointer ABI used to describe packet buffers in hardware-facing descriptors and metadata.
- Important symbols/configuration: `union cvmx_buf_ptr` exposes the same 64-bit value as `void *`, `uint64_t`, or structured fields: `addr`, `size`, `pool`, `back`, and `i`.
- Dependencies: only needs fixed-width integers and `__BIG_ENDIAN_BITFIELD`; no register-address helpers or SoC-family branching.
- Integration role: this is a compact wire-format/descriptor-format definition shared by packet I/O code. The comment explains semantics that software must preserve, especially `back` as cache-line rollback distance and `i` as the inbound/free-pick inversion bit.
- Risks: this union mixes a native pointer and a hardware-encoded 64-bit value, so it is only safe when surrounding code understands that `ptr` is an alias view, not a normal C heap pointer. Bitfield packing and endianness remain ABI-critical.
- Study notes: the structure is intentionally minimal; the key conceptual distinction is that `addr` points to payload start, not buffer base, and `back` is required to reconstruct the actual allocation start for free/recycle paths.

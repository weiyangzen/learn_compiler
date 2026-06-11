# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-fau.h

Source group: `group-000777-3101321630d7`
Grouped report: `Docs/researches/groups/group-000777-3101321630d7_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-fau.h`
- Purpose: inline interface to the Fetch-and-Add Unit, exposing synchronous, tag-wait, asynchronous, add, and write operations across 8/16/32/64-bit register widths.
- Important symbols: bit-range macros (`CVMX_FAU_BITS_*`), `cvmx_fau_op_size_t`, tagwait result structs, `cvmx_fau_async_tagwait_result_t`, endianness-driven `SWIZZLE_*` constants, address builders `__cvmx_fau_store_address`, `__cvmx_fau_atomic_address`, and `__cvmx_fau_iobdma_data`.
- Dependencies/integration: expects `cvmx_build_io_address`, `CVMX_ADD_IO_SEG`, `cvmx_build_bits`, typed register enums from `cvmx-config.h`, MMIO helpers like `cvmx_read64_int*`/`cvmx_write64_int*`, and `cvmx_send_single` for async IOBDMA.
- Integration role: provides the architecture-facing atomic primitive layer used by shared counters, tag-sensitive synchronization, and scratchpad-based async command completion.
- Risks/study notes: comments note only low 22 bits of add values are usable for 32/64-bit operations; register numbers must obey width alignment; little-endian access requires XOR swizzling, so raw register addresses are not portable across endianness; async APIs require 8-byte aligned scratch addresses.

# Research: sources/bpf-next/lib/842/842_decompress.c

Source group: `group-003956-8f5e4fa4ebed`
Grouped report: `Docs/researches/groups/group-003956-8f5e4fa4ebed_research.md`

## `sources/bpf-next/lib/842/842_decompress.c`
- Purpose: software decoder for 842-compressed streams, exported as `sw842_decompress()`. It consumes template opcodes until `OP_END`, then validates the appended big-endian CRC32 against the produced output.
- Important symbols: `decomp_ops` is the inverse template table used by `do_op()`; `next_bits()` is the bitstream reader with split-read handling; `do_data()` writes literal 2/4/8-byte chunks in big-endian form; `do_index()`/`__do_index()` replay earlier output through width-specific rolling FIFOs.
- State model: `struct sw842_param` only tracks bitstream cursor and output window, unlike the compressor’s hash-heavy state. The reference model is implicit in already-decoded output, with offsets normalized against `I2/I4/I8_FIFO_SIZE`.
- Configuration/dependencies: depends on `842.h` and optional counters in `842_debugfs.h`. Built under `CONFIG_842_DECOMPRESS`.
- Integration role: pairs with the compressor but is also designed to decode streams from other 842 producers as long as the format matches the shared constants in `842.h`.
- Risks/study notes: bounds checking is strict and returns `-ENOSPC`, `-EOVERFLOW`, or `-EINVAL` for malformed streams. `OP_REPEAT` requires a prior 8-byte block, so leading repeat opcodes are rejected. The decoder trusts opcode numbers enough to dispatch into `decomp_ops`, so consistency between `comp_ops` and `decomp_ops` is a key maintenance concern.

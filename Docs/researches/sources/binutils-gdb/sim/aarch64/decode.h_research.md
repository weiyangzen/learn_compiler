# Research: sources/binutils-gdb/sim/aarch64/decode.h

Source group: `group-000593-3054b2c1a8f8`
Grouped report: `Docs/researches/groups/group-000593-3054b2c1a8f8_research.md`

## `sources/binutils-gdb/sim/aarch64/decode.h`
Purpose: provides decode-time enums and inline bitfield helpers for classifying AArch64 instruction words.

Important symbols/configuration:
- Condition and addressing enums: `CondCode`, `WriteBack`, `Scaling`, `ScaleShift`, `Extension`, `Shift`.
- Bit utilities: `mask32`, `mask64`, `pick32`, `pick64`, `pickshift32`, `pickbits32`, `pickbits64`, `uimm`, `simm32`, `simm64`.
- Dispatch helpers break the 32-bit instruction word into major decode groups: `dispatchGroup`, `dispatchPseudo`, `dispatchDPImm`, `dispatchLS`, `dispatchDPReg`, `dispatchBrExSys`.
- Corresponding enums document opcode space partitioning: `DispatchGroup`, `DispatchPseudo`, `DispatchDPImm`, `DispatchLS`, `DispatchDPReg`, `DispatchBr`.

Dependencies:
- Includes `cpustate.h`, though most content is self-contained bit manipulation.
- Intended for decoder/executor code not shown here.

Integration role:
- Forms the low-level decoding vocabulary for routing instruction words into execution routines.

Risks:
- `mask32` uses `((1 << nbits) - 1) << lo`; shifting a 32-bit `1` by 32 would be undefined. Visible callers likely avoid full-width ranges, but the helper itself is not fully defensive.
- `mask64` uses `1L`; correctness depends on `long` width being sufficient for intended ranges on host platforms.
- `pick32`/`pick64` do masking only, not right-shifting; callers must choose between `pick*` and `pickbits*` carefully.

Study notes:
- The enum names encode the ARM ARM decode tree and are useful for mapping simulator control flow to instruction classes.
- The TODO explicitly says AdvSIMD secondary decode is incomplete in this header layer.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUInstructionSelector.cpp`

This chunk contains renderer/helper methods used by `AMDGPUInstructionSelector` to translate matched generic/selection operands into AMDGPU machine-instruction operands, mostly immediates encoding cache policy, modifiers, rounding modes, frame indices, and inline-immediate legality.

Important symbols and behavior:

- `renderExtractCpolSetGLC` masks an input cache-policy immediate using GFX12-aware `AMDGPU::CPol::ALL` vs `ALL_pregfx12`, then forcibly sets `AMDGPU::CPol::GLC`.
- The preceding visible swizzle renderer similarly extracts `CPol::SWZ` or `SWZ_pregfx12` depending on `AMDGPU::isGFX12Plus(STI)`.
- `renderFrameIndex` emits a frame index from `MI.getOperand(1)`, ignoring the passed `OpIdx`.
- `renderFPPow2ToExponent` reads an FP immediate from operand 1, computes `APFloat::getExactLog2Abs()`, asserts the value is exact, and emits the exponent.
- `renderRoundMode` remaps LLVM/GISel rounding-mode enum values into AMDGPU `FP_ROUND_*` encoding with `(imm + 3) % 4`.
- `renderVOP3PModsNeg`, `renderVOP3PModsNegs`, and `renderVOP3PModsNegAbs` build `SISrcMods` bitmasks, always starting from `OP_SEL_1`, then conditionally adding/toggling `NEG`, `NEG_HI`, and `ABS`.
- `renderPrefetchLoc` converts a cache-policy scope-like immediate from operand 2 into encoded `CPol::SCOPE_*` bits and clamps CU prefetch scope upward to `SCOPE_SE` when `Subtarget->hasSafeCUPrefetch()` is false.
- `renderScaledMAIIntrinsicOperand` maps a 2-bit immediate into `SISrcMods::OP_SEL_0` and `OP_SEL_1`.
- `isInlineImmediate(APInt)` and `isInlineImmediate(APFloat)` delegate inline-constant legality to `TII.isInlineConstant`.

Visible dependencies include `MachineInstr`, `MachineInstrBuilder`, `APInt`, `APFloat`, `AMDGPU::CPol`, `AMDGPU::isGFX12Plus`, `SISrcMods`, `STI`, `Subtarget`, and `TII`. These helpers are tightly integrated with instruction-selection pattern rendering: they are small adapter functions that encode target-specific operand formats after a match has selected an AMDGPU instruction form.

Risks and edge cases:

- Several renderers hard-code operand indices `1` or `2` instead of using `OpIdx`; this is intentional only if the generated matcher always calls them with the expected instruction shape.
- `renderFPPow2ToExponent` relies on an assertion for exact powers of two; non-assert builds would still emit `INT_MIN` if called incorrectly.
- Cache-policy masking is architecture-version-sensitive, so incorrect `STI` or pre-GFX12/GFX12 bit definitions would silently encode wrong policy bits.
- `renderPrefetchLoc` depends on `SCOPE_MASK`, `SCOPE_SHIFT`, and the safety rule for CU prefetch; this is ABI/hardware-behavior sensitive.
- The `SISrcMods` functions use XOR from a default `OP_SEL_1` value. This works only if the intended operation is toggling bits from that baseline, not unconditional OR in all cases.

Study notes: this chunk is useful for understanding how AMDGPU GlobalISel lowers abstract operands into compact target encodings. Pay particular attention to operand-number assumptions, GFX12 policy differences, and the distinction between semantic enum values and final encoded immediate fields.

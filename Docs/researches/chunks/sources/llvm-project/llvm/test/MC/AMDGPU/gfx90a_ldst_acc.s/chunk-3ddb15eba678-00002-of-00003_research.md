## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx90a_ldst_acc.s`

Partial chunk of an LLVM MC AMDGPU assembler/disassembler test for GFX90A accumulator-register load/store support.

**Purpose:**  
This assembly test validates that GFX90A accepts AGPR (`aN`, `a[lo:hi]`) operands for many memory, atomic, DS, flat/global/scratch, and image instructions, while non-GFX90A targets reject the same forms. Each instruction is paired with `FileCheck`-style expectations for successful encoding under `GFX90A` and diagnostic expectations under `NOT-GFX90A`.

**Important symbols and configuration:**
- Check prefixes visible here:
  - `GFX90A`: expected disassembly/assembly output and exact byte encoding.
  - `NOT-GFX90A`: expected assembler diagnostics for unsupported AGPR memory operands.
- Register classes exercised:
  - AGPR scalar lanes: `a0`, `a1`, `a2`, `a5`, `a252`, `a255`.
  - AGPR tuples: `a[2:3]`, `a[2:5]`, `a[6:9]`, `a[252:255]`, etc.
  - VGPR address/data operands: `v1`, `v255`, `v[2:3]`, `v[252:255]`.
  - SGPR resource/base operands: `s[8:15]`, `s[92:99]`, `s2`, `flat_scratch_lo`, `flat_scratch_hi`, `vcc_lo`, `vcc_hi`.
- Operand modifiers covered:
  - DS offsets: `offset:4`, `offset:65535`, `offset0`, `offset1`.
  - Flat offsets: `offset:4095`, `offset:7`.
  - Global/scratch signed offsets: `offset:-1`, `offset:-4096`, `offset:4095`.
  - Cache/semantic flags: `glc`, `slc`, `lwe`, `da`, `d16`, `unorm`, `gds`.
  - Swizzle syntax: `offset:swizzle(BITMASK_PERM,"00p00")`.

**Instruction families covered in this chunk:**
- DS atomics and arithmetic: `ds_cmpst_*`, `ds_inc_*`, `ds_dec_*`, `ds_min_*`, `ds_max_*`, `ds_or_*`, `ds_xor_*`, `ds_sub_*`, `ds_rsub_*`, return variants, `ds_mskor_*`, `ds_wrap_*`, `ds_wrxchg_*`.
- DS reads/writes: `ds_read*`, `ds_write*`, `ds_read2*`, `ds_write2*`, including `st64`, `b8/b16/b32/b64/b96/b128`, and `d16_hi` forms.
- GWS/DS control: `ds_gws_barrier`, `ds_gws_init`, `ds_gws_sema_br`, `ds_consume`, `ds_swizzle_b32`, `ds_permute_b32`.
- Flat/global/scratch memory and atomics using AGPR payloads or destinations.
- Image loads/stores/samples/atomics with AGPR data operands and `dmask` variations.

**Dependencies and integration role:**  
This file is part of LLVM’s MC layer tests for the AMDGPU backend. It depends on the assembler parser, operand validation, instruction definitions, encoder, and diagnostic machinery for AMDGPU. The expected byte arrays make it an ABI/binary-encoding regression test: changes to instruction definitions, operand classes, feature predicates, or encoding fields will surface as test failures.

**Risks:**  
- Very high duplication makes mechanical edits error-prone; a single incorrect check prefix, line reference, or byte field can silently test the wrong behavior.
- Diagnostics differ by operand position: some failures expect `operands are not valid for this GPU or mode`, others expect `invalid operand for instruction`, and some mention `invalid register class: agpr loads and stores not supported on this GPU`. These distinctions are part of the test contract.
- Boundary registers and offsets are intentional. Examples include `a255`, `a[252:255]`, `v255`, `offset:65535`, `offset:4095`, and `offset:-4096`; they should not be “simplified.”
- The chunk begins mid-file and ends mid-instruction group, so run lines and full test invocation setup are not visible here.

**Study notes:**  
Read this as a generated or matrix-style conformance test. The main behavior under study is not instruction semantics, but whether AGPR operands are accepted only on GFX90A and encoded into the expected byte positions. The repeating pattern is useful for learning AMDGPU encoding layout: early bytes usually reflect offset/opcode/modifier bits, while later bytes encode VGPR/AGPR/SGPR register numbers and tuple starts.

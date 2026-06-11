## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop3_from_vopc.s`

This chunk is a dense LLVM MC assembler test matrix for GFX11 AMDGPU `v_cmp_*_e64` instructions emitted in VOP3 form. It verifies both accepted encodings and expected assembler rejections across many compare predicates and operand widths: unsigned/signed integer (`u16/u32/u64`, `i16/i32/i64`) and floating-point (`f16/f32/f64`) with condition variants such as `le`, `lt`, `lg`, `ne`, `neq`, `nge`, `ngt`, `nle`, `nlg`, `nlt`, `o`, and `t`.

Important visible symbols/configuration are the FileCheck prefixes embedded in comments:
- `W32` and `W64` validate successful assembly for wave32 vs wave64 forms.
- `W32-ERR` and `W64-ERR` assert `invalid operand for instruction` on the wrong destination shape.
- `GFX11` marks cases accepted generally on GFX11, especially `null` destinations.
The dominant rule under test is destination-width legality by wave mode:
- Wave32 accepts scalar-style destinations like `s5`, `s105`, `vcc_lo`, `vcc_hi`, `ttmp15`.
- Wave64 requires 64-bit pair destinations like `s[10:11]`, `s[104:105]`, `vcc`, `ttmp[14:15]`.
- `null` is accepted as a sink destination in both styles where the file uses `GFX11`.
The chunk also exercises operand-space coverage: VGPRs (`v1`, `v[1:2]`, `.l/.h` half selectors), SGPRs, special registers (`vcc`, `exec`, `m0`, `src_scc`, `ttmp*`, `null`), inline literals (`-1`, `0.5`, `0xfe0b`, `0xaf123456`, `0x3800`), and VOP3 modifiers like `op_sel:[1,0,0]`, absolute/negate syntax (`-|...|`), and `clamp`.

Dependencies and integration role are local to LLVM’s MC test pipeline: this source depends on LLVM’s AMDGPU assembler/parser, operand validation, encoding logic, and FileCheck-based test harness behavior expressed by the `// PREFIX:` comment format. The file acts as a regression suite for the assembler’s GFX11-specific lowering/validation of VOPC-derived VOP3 compare instructions, especially around wavefront-size-sensitive destination register classes and modifier encoding bits.

Main risks visible in this chunk are maintenance and coverage drift rather than algorithmic bugs in the file itself:
- The matrix is highly repetitive, so future ISA changes can leave many stale expected encodings or error modes.
- Operand-validity policy is encoded implicitly through examples rather than summarized once, which makes mistakes harder to spot.
- Because this is only a mid-file chunk, study it as pattern-driven data: compare predicate families share the same operand legality structure, while only opcode bytes and some modifier bits change.
Study note: the quickest way to read this chunk is by grouping cases into templates:
1. Same operand families repeated for each predicate.
2. First block: wave32-valid scalar destination, wave64 error.
3. Second block: wave64-valid pair destination, wave32 error.
4. Special sink cases with `null` under `GFX11`.
5. Modifier subcases (`op_sel`, abs/neg, `clamp`) to confirm encoding-bit handling.

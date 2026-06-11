## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx90a_ldst_acc.s`

Partial view of an LLVM MC assembler test for AMDGPU GFX90A load/store instructions using accumulator registers `a*`. The chunk verifies that these operands assemble on `GFX90A` with exact encodings and are rejected for `NOT-GFX90A`.

Purpose: exercise MC parsing/encoding for scratch and typed-buffer memory operations targeting accumulator registers. The repeated `// GFX90A:` lines assert canonical printed assembly and byte encodings; `// NOT-GFX90A:` lines assert diagnostics at specific columns with `invalid operand for instruction`.

Important tested symbols and configurations:
- Scratch loads into accumulator registers: `scratch_load_dwordx3`, `scratch_load_dwordx4`, `scratch_load_ubyte`, `scratch_load_sbyte`, `scratch_load_ushort`, `scratch_load_sshort`, plus `_d16` and `_d16_hi` variants.
- Scratch stores from accumulator registers: `scratch_store_byte`, `scratch_store_short`, `scratch_store_dword`, `scratch_store_dwordx2/x3/x4`, plus `_d16_hi` variants.
- TBuffer accumulator forms: `tbuffer_load_format_x/xy/xyz/xyzw` and `tbuffer_store_format_x/xy/xyzw`.
- Accumulator register operands include scalar forms like `a5`, `a255` and ranges like `a[2:5]`, `a[252:255]`, `a[254:255]`.
- Addressing/resource operands include `off`, `v0`, `s2`, `s3`, `s101`, `s[4:7]`, `ttmp[4:7]`, `ttmp1`, `flat_scratch_lo`, `flat_scratch_hi`, `vcc_lo`, and `vcc_hi`.
- Offset boundary coverage includes no explicit offset, `offset:-1`, lower bound `offset:-4096`, and upper bound `offset:4095`.
- Cache/control modifiers covered include `glc` and `slc`.
- TBuffer format syntax checks `dfmt`/`nfmt` aliases into canonical `format:[...]`, including `BUF_DATA_FORMAT_RESERVED_15`, `BUF_DATA_FORMAT_INVALID`, and `BUF_NUM_FORMAT_USCALED`.

Dependencies and integration role: this is an assembler/FileCheck-style regression test consumed by LLVM’s MC test infrastructure. It depends on AMDGPU target instruction definitions, operand validators, register naming, diagnostic positioning, disassembler/printer canonicalization, and binary encoding tables for GFX90A.

Risks: the test is highly encoding-sensitive; legitimate changes to operand classes, register numbering, format-name printing, or diagnostic columns can cause widespread failures. The repeated pattern also means copy/paste mistakes in expected encodings or `@LINE` offsets would be easy to introduce. Since this chunk is partial, the RUN lines and full prefix setup are not visible here.

Study notes: read this as a matrix test. Each instruction family is checked across accumulator destination/source widths, special scalar operands, offset limits, and modifier bits. The core behavior under test is that accumulator-register memory forms are GFX90A-specific: valid encodings under `GFX90A`, invalid operands under non-GFX90A configurations.

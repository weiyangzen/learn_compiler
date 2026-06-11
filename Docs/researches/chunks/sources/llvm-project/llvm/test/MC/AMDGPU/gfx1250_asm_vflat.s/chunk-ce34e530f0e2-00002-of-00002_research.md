## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vflat.s`

This chunk is an LLVM MC assembler test for AMDGPU `gfx1250` flat/vflat memory instructions, focused on the `scale_offset` operand and related encodings. Each assembly instruction is paired with `FileCheck`-style expectations for two targets: `GFX12-ERR` expects rejection on `gfx1200`, while `GFX1250` expects accepted assembly and exact machine-code bytes.

Important covered instructions include:

- `flat_load_*` variants for byte, halfword, dword, and D16 forms.
- `flat_store_*` variants for `b8`, `b16`, `b32`, `b64`, `b96`, `b128`, and D16 high forms.
- `flat_prefetch_b8`.

The recurring configuration under test is:

```asm
offset:64 scale_offset
```

For most load/store cases, `scale_offset` is expected to be invalid on generic `gfx12`/`gfx1200` but valid on `gfx1250`. The error checks pin diagnostics to operand columns, while the success checks pin canonical printed mnemonics and byte encodings. One notable canonicalization is:

```asm
flat_load_dword ...
// GFX1250: flat_load_b32 ...
```

Dependencies are LLVM’s MC assembler/disassembler test infrastructure and AMDGPU target-specific instruction definitions. The test depends on exact mnemonic parsing, operand validation, GPU feature gating, diagnostic positioning, alias/canonical mnemonic printing, and binary encoding stability.

Integration role: this file protects the AMDGPU assembler surface for `gfx1250` vflat/flat memory instructions. It verifies that newer operand support does not accidentally become accepted on older `gfx1200`, and that accepted `gfx1250` instructions encode to the intended 12-byte instruction forms.

Risks and maintenance notes:

- Exact byte encodings make this sensitive to intentional encoding-table changes.
- Column-number diagnostics are brittle if instruction spelling or operands are reformatted.
- The `GFX12-ERR` vs `GFX1250` split is important; accidentally weakening feature predicates could make older GPUs accept unsupported operands.
- Alias behavior such as `flat_load_dword` printing as `flat_load_b32` should be preserved unless the assembler’s canonical naming policy changes deliberately.

Study notes: this chunk is useful for understanding how LLVM tests AMDGPU ISA evolution: unsupported features are checked with negative diagnostics, while supported `gfx1250` behavior is checked through both assembly syntax and emitted machine code.

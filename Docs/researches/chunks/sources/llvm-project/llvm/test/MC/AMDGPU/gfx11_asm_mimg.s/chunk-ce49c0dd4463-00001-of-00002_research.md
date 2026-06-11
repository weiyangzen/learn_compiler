## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_mimg.s`

**Purpose:** Partial LLVM MC regression test for AMDGPU GFX11 MIMG instruction assembly encodings. It runs:

```sh
llvm-mc -triple=amdgcn -mcpu=gfx1100 -show-encoding %s | FileCheck %s --check-prefix=GFX11
```

The visible chunk checks that `llvm-mc` parses many image-memory instruction forms and emits exact byte encodings for `gfx1100`.

**Important symbols/configuration:**
- `GFX11` is the sole `FileCheck` prefix in this chunk.
- Instruction families covered include:
  - Atomics: `image_atomic_add/and/cmpswap/dec/inc/or/smax/smin/sub/swap/umax/umin/xor`
  - BVH ray queries: `image_bvh64_intersect_ray`, `image_bvh_intersect_ray`
  - Gather: `image_gather4*`, including `_b`, `_c`, `_cl`, `_l`, `_lz`, `_o`, `h`, and combinations
  - Metadata/load/store/sample: `image_get_lod`, `image_get_resinfo`, `image_load*`, `image_msaa_load`, `image_sample*`, `image_store*`
- Operand/modifier coverage includes `dmask`, `dim:SQ_RSRC_IMG_*`, `unorm`, `a16`, `d16`, `tfe`, `glc`, `slc`, `dlc`, and `lwe`.
- Register coverage deliberately probes boundary encodings with low and high VGPR ranges such as `v1`, `v255`, `v[252:255]`, `v[254:255]`, SGPR ranges like `s[96:103]`, and `ttmp[8:15]`.

**Dependencies:** This is a lit/FileCheck assembler test depending on LLVM’s AMDGPU MC layer, `llvm-mc`, target feature selection for `-mcpu=gfx1100`, and exact MIMG encoding definitions. It is source-level test data, not executable application code.

**Integration role:** The file validates the AMDGPU assembler parser and encoder for GFX11 image instructions. It protects instruction definitions, operand parsing, register range handling, modifier bits, resource/sampler operand encoding, and dimension-specific address arity from silent regressions.

**Risks:** The test is highly repetitive and exact-byte based, so it is intentionally brittle to encoding changes. It appears to be positive coverage only in this chunk; parser rejection/error cases are not visible. The chunk ends mid-file at an `image_store_pck` check, so later coverage and file-level structure are unavailable here.

**Study notes:** The test is useful as an encoding map: compare related variants to see how opcode bytes change for `a16`, `d16`, `_cl`, `_o`, `_g16`, and sampling mode suffixes. Many cases pair minimal and maximum register ranges, which is important for catching off-by-one register-count and operand-width bugs in MIMG parsing.

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrAVX512.td` (chunk 1/3)

This chunk is the AVX-512 TableGen core for X86 instruction definition reuse. It builds large families of EVEX instructions from a small set of multiclasses, covering masked/unmasked/zero-masked forms, pseudo ops, pattern selection, and encoding/scheduling metadata used by LLVM instruction selection, asm printing/parsing, machine encoding, and post-RA lowering.

**Important symbols/configuration**
- `AVX512_maskable_*` family is the main abstraction layer. It generates plain, `{k}`, and `{k}{z}` forms and wires them to DAG patterns such as `vselect_mask`, tied `$dst` passthrough operands, commutation flags, and mask constraints.
- Specialized variants handle scalar ops, 3-source ops, casted passthroughs, compares-to-mask (`AVX512_maskable_cmp`, `*_custom_cmp`), conversions, and FMA-style tied operands.
- Feature predicates gate availability and legality: `HasAVX512`, `HasVLX`, `HasDQI`, `HasBWI`, `HasBF16`, `HasFP16`, `HasCDI`, `HasVBMI`, `NoVLX`, `NoDQI`, `HasEGPR`, `In64BitMode`, `OptForSize`, `OptForSpeed`.
- Encoding/scheduling knobs are pervasive: `EVEX`, `EVEX_V128/V256/V512`, `EVEX_K/KZ/B`, `REX_W`, `WIG`, `VEX_LIG`, `EVEX_CD8<...>`, and many `SchedWrite*` classes.
- Vector type descriptors like `X86VectorVTInfo` / `AVX512VLVectorVTInfo` drive register classes, memory operands, broadcast strings, subregister indices, zero constants, and load/store fragments.

**Visible instruction groups**
- Pseudos/constants: `AVX512_*_SET0`, `*_SETALLONES`, `*_SEXT_MASK_*`, scalar zero pseudos such as `AVX512_FsFLD0SS/SD/SH`.
- Insert/extract families: `VINSERTF/I*`, `VEXTRACTF/I*`, plus many alternative-type and mask+bitcast lowering patterns.
- Broadcast families:
  - scalar broadcasts `VBROADCASTSS/SD`, `VPBROADCAST*`
  - subvector broadcasts `VBROADCASTI/F{32X4,64X4,64X2,32X8,...}`
  - mask-to-vector broadcasts `VPBROADCASTMW2D`, `VPBROADCASTMB2Q`
- Permute/blend: `VPERMI2*`, `VPERMT2*`, `VBLENDM*`, `VPBLENDM*`.
- Compare/fpclass:
  - scalar FP compares `VCMPSSZ`, `VCMPSDZ`, `VCMPSHZ`
  - packed integer compares `VPCMPEQ*`, `VPCMPGT*`, generic `VPCMP*` / `VPCMPU*`
  - packed FP compare families `VCMPPS/PD/PH`
  - `VFPCLASS*` scalar/vector families.
- Mask register support:
  - moves `KMOVB/W/D/Q`, GPR<->kreg, load/store, bitconvert helpers
  - unary/binary/test/shift ops: `KNOT`, `KAND`, `KOR`, `KXNOR`, `KXOR`, `KANDN`, `KADD`, `KORTEST`, `KTEST`, `KSHIFTL/R`
  - unpack/set-constant helpers: `KUNPCK*`, `KSET0/1*`.
- Loads/stores/moves:
  - aligned/unaligned vector loads/stores `VMOVAPS/APD/UPS/UPD/DQA*/DQU*`
  - no-VLX spill pseudos
  - scalar moves `VMOVSS/SD/SH` with mask-aware lowering
  - GPR/scalar/vector move bridges such as `VMOVDI2PDI*`, `VMOVPQIto64*`, `VMOV64toSD*`.
- Non-temporal moves: `VMOVNTDQA`, `VMOVNTDQ`, `VMOVNTPD`, `VMOVNTPS`.
- Integer arithmetic begins here with generic builders and instantiated ops like `VPADD`, `VPSUB`, saturating add/sub, `VPMULLD/W`; the chunk ends during `VPMULLQ`.

**Dependencies and integration role**
- Depends heavily on other X86 TableGen infrastructure not shown here: base instruction classes (`AVX512`, `AVX512PI`, `AVX512AIi8`, etc.), DAG nodes (`X86VPermt2`, `X86cmpm`, `masked_load`, `masked_store`, `X86VBroadcast*`), register classes (`VR128X/256X/512`, `VK*`, `GR*`, `FR*`), and scheduler models.
- This file is integration glue between LLVM IR/SelectionDAG idioms and concrete EVEX opcodes. Many patterns are legalization/canonicalization bridges:
  - widening narrow ops to 512-bit when `NoVLX`
  - commuting load operands to fit instruction forms
  - matching bitcasts around broadcasts/inserts/extracts/permutes
  - tying passthrough operands for mask semantics
  - routing pseudos to later expansion passes like `ExpandPostRAPseudos`.

**Risks / maintenance traps**
- Pattern density is very high; small changes can create ambiguity, missed folds, or unintended instruction preference shifts.
- Mask semantics are subtle: `{k}` passthrough vs `{k}{z}` zeroing is encoded through tied operands, `vselect_mask`, and special-cased scalar select nodes. Regressions here would silently change inactive-lane behavior.
- `NoVLX` lowerings rely on widening/extracting via subregisters; correctness depends on exact subreg indices, zeroing behavior, and mask width conversions.
- Several families intentionally disable unmasked patterns (`null_frag`) to reserve DQ/VBMI/BWI forms for masked cases only; removing that guard would change codegen selection.
- Many compare/broadcast/permute paths use `bitconvert`-based alternative typing. Those patterns are powerful but hard to reason about and easy to break if type/legalization rules change.
- Alias/pseudo instructions (`*.s`, SET0/SET1, no-VLX spill pseudos) mean final machine instructions may not resemble the matched node directly.

**Study notes**
- Best reading order in this chunk: start with `AVX512_maskable_custom` and `AVX512_maskable_common`, then `*_split`, `*_3src`, and compare variants. Most later families are thin wrappers over those templates.
- Track three axes while reading instantiated defs: feature predicate, vector width suffix (`Z`, `Z256`, `Z128`), and memory form (`rr`, `rm`, `rmb`, `mr`, `k`, `kz`).
- When debugging codegen, search for:
  - the instruction family `defm`
  - nearby lowering multiclasses for `NoVLX`, bitcasts, or broadcast forms
  - pseudo/alias definitions that may rewrite or rename the chosen op.
- This is only chunk 1/3; arithmetic/logical families after `VPMULLQ` are incomplete in the visible prompt.

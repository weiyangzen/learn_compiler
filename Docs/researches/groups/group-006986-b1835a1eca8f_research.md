## `sources/llvm-project/llvm/test/Object/AMDGPU/elf-header-flags-mach.yaml`
Purpose: exhaustive round-trip test for AMDGPU ELF `e_flags` machine encodings across legacy `r600` 32-bit objects and `amdgcn` 64-bit objects. Important visible config is the `<BITS>`/`<MACH>` template expanded by `sed`, the `EF_AMDGPU_MACH_*` enum coverage, and the expected `llvm-readobj`/`obj2yaml` spellings and numeric values; integration is through `yaml2obj`, `llvm-readobj`, and `obj2yaml`. Risk/study note: this is a large golden table, so enum renumbering, string spelling changes, or adding new machines requires synchronized updates in both forward and reverse checks.

## `sources/llvm-project/llvm/test/Object/AMDGPU/elf-header-flags-sramecc.yaml`
Purpose: validates AMDGPU SRAM ECC feature-bit encoding alone and in combination with a machine flag and XNACK. Important symbols are `EF_AMDGPU_FEATURE_SRAMECC_V3`, `EF_AMDGPU_FEATURE_XNACK_V3`, and `EF_AMDGPU_MACH_AMDGCN_GFX900`; the three YAML docs exercise flag ordering and `EF_AMDGPU_MACH_NONE` canonicalization in `obj2yaml`. Risk/study note: mixed feature/machine bitsets are ABI-sensitive, so any canonical ordering or default-machine changes would break this test.

## `sources/llvm-project/llvm/test/Object/AMDGPU/elf-header-flags-xnack.yaml`
Purpose: checks AMDGPU XNACK feature-bit serialization with and without an explicit GFX801 machine. Important config is `EF_AMDGPU_FEATURE_XNACK_V3` plus `EF_AMDGPU_MACH_AMDGCN_GFX801`, with `yaml2obj` producing ELF64 AMDGPU and `obj2yaml` normalizing the no-machine case to `EF_AMDGPU_MACH_NONE`. Risk/study note: the test is small but specifically guards canonical flag rendering and feature/machine coexistence.

## `sources/llvm-project/llvm/test/Object/AMDGPU/elf-header-osabi.yaml`
Purpose: verifies AMDGPU-specific ELF OSABI values for HSA, PAL, and Mesa3D. Important fields are `OSABI: ELFOSABI_AMDGPU_HSA/PAL/MESA3D`; integration is via `yaml2obj`, `llvm-readobj --file-headers`, and `obj2yaml` round-trip checks. Risk/study note: any enum rename or pretty-printer change in OS/ABI names will surface here.

## `sources/llvm-project/llvm/test/Object/AMDGPU/elf32-unknown.yaml`
Purpose: minimal smoke test that an `EM_AMDGPU` ELF32 relocatable object is recognized as `elf32-amdgpu`. Important configuration is just `Class: ELFCLASS32`, little-endian data, `ET_REL`, and `EM_AMDGPU`; integration is `yaml2obj` to `llvm-readobj`. Study note: this guards format identification independently of AMDGPU-specific flags or OSABI fields.

## `sources/llvm-project/llvm/test/Object/AMDGPU/elf64-unknown.yaml`
Purpose: ELF64 counterpart to the previous smoke test, checking `Format: elf64-amdgpu`. Important fields are `ELFCLASS64`, `ET_REL`, and `EM_AMDGPU`; it depends only on `yaml2obj` and `llvm-readobj`. Study note: together with the ELF32 test, this isolates class-based format dispatch from richer AMDGPU metadata.

## `sources/llvm-project/llvm/test/Object/AMDGPU/lit.local.cfg`
Purpose: target gate for the AMDGPU object tests. The only configuration is `config.unsupported = True` unless `"AMDGPU"` appears in `config.root.targets`; integration is with lit test discovery. Risk/study note: misconfigured target lists silently skip the whole directory.

## `sources/llvm-project/llvm/test/Object/AMDGPU/objdump.s`
Purpose: assembly/disassembly golden test for `llvm-objdump` on `amdgcn` code assembled by `llvm-mc` for `-mcpu=tonga`. Important visible symbols are two HSA kernels, `.amd_kernel_code_t` metadata blocks, labeled basic blocks, and expected exact opcode bytes for scalar/vector/flat instructions; integration is assembler output piped directly into `llvm-objdump -d`. Risk/study note: this is encoding-sensitive and will fail on instruction printer formatting changes, address layout shifts, or kernel prologue metadata changes.

## `sources/llvm-project/llvm/test/Object/ARM/lit.local.cfg`
Purpose: lit gate for ARM-specific object tests. It only checks for `"ARM"` in `config.root.targets` and marks the directory unsupported otherwise. Study note: this is infrastructure, not format logic.

## `sources/llvm-project/llvm/test/Object/BPF/lit.local.cfg`
Purpose: lit gate for BPF object tests. It depends on the `"BPF"` target being present in `config.root.targets`. Study note: any missing BPF backend causes these tests to be skipped rather than fail.

## `sources/llvm-project/llvm/test/Object/BPF/yaml2obj-elf-bpf-rel.yaml`
Purpose: builds a synthetic BPF ELF with text, `.stack_sizes`, BSS, and relocation sections to verify both relocation decoding and stack-size reporting. Important symbols/config are `R_BPF_64_64` against global `g`, `R_BPF_64_ABS64` against `.text`, the `.stack_sizes` section linked to `.text`, and a global `test` function symbol; integration is `yaml2obj` to `llvm-readobj -r --stack-sizes`. Risk/study note: this covers nontrivial section/link relationships, so errors in section ordering, symbol indexing, or BPF stack-size metadata handling will show up here.

## `sources/llvm-project/llvm/test/Object/Inputs/COFF/data-dir-out-of-bounds.yaml`
Purpose: canned COFF/PE input with a relocation data-directory RVA/size pair that points outside the actual `.reloc` section payload. Important visible config is the fully populated optional header plus `.text/.rdata/.data/.reloc` layout, especially `BaseRelocationTable.RelativeVirtualAddress: 14288` versus section placement. Study note: this is input data for negative or robustness tests elsewhere; the risk it models is PE data-directory bounds validation.

## `sources/llvm-project/llvm/test/Object/Inputs/COFF/dwarf-debug-only.yaml`
Purpose: canned PE/COFF image carrying mostly empty runtime sections plus a populated `.buildid` and a tiny `.debug_info` section. Important configuration is the large RVA map in the optional header and the debug-only `.debug_info` content `DEADBEEFBAADF00D`; integration role is as a reusable fixture for readers that must tolerate sparse sections and debug content without full program data. Study note: section RVAs and sizes are the main ABI-relevant fields here, not the empty payloads.

## `sources/llvm-project/llvm/test/Object/Inputs/COFF/empty-drectve.yaml`
Purpose: minimal COFF object containing an empty `.drectve` linker-directive section. Important symbols are the `.drectve` section itself with `IMAGE_SCN_LNK_INFO|IMAGE_SCN_LNK_REMOVE` and a matching static section symbol. Study note: useful for testing that an empty directive section is preserved/parsed without requiring any directive payload.

## `sources/llvm-project/llvm/test/Object/Inputs/COFF/i386.yaml`
Purpose: synthetic 32-bit COFF object with code, data, relocations, and external symbols for x86. Important visible symbols are `_main`, `L_.str`, `_puts`, `_SomeOtherFunction`, and the relocation kinds `IMAGE_REL_I386_DIR32` and `IMAGE_REL_I386_REL32`; section definitions encode lengths and relocation counts. Risk/study note: this is a compact fixture for symbol/relocation consumers, and its correctness depends on relocation offsets matching the raw instruction bytes.

## `sources/llvm-project/llvm/test/Object/Inputs/COFF/weak-externals.yaml`
Purpose: fixture for COFF weak externals on ARMNT. Important symbols are `Function` with `IMAGE_SYM_CLASS_WEAK_EXTERNAL` plus `WeakExternal.TagIndex: 9` and `Characteristics: IMAGE_WEAK_EXTERN_SEARCH_LIBRARY`, and the fallback symbol `.weak.Function.default` using section number `-1`. Study note: the main ABI point is symbol-table encoding of weak-external indirection rather than section content.

## `sources/llvm-project/llvm/test/Object/Inputs/COFF/x86-64.yaml`
Purpose: synthetic AMD64 COFF object with code, data, CRT initialization data, relocations, and standard/external symbols. Important visible items are `main`, `puts`, `SomeOtherFunction`, the C++-mangled static function `??__Ex@@YAXXZ`, `IMAGE_REL_AMD64_REL32` relocations in `.text`, and an `IMAGE_REL_AMD64_ADDR64` relocation in `.CRT$XCU`. Risk/study note: this fixture exercises both normal code relocations and constructor-pointer style data relocations.

## `sources/llvm-project/llvm/test/Object/Inputs/MachO/bind-negative-skip.yaml`
Purpose: raw Mach-O fixture designed to test dyld bind decoding when `BIND_OPCODE_DO_BIND_ULEB_TIMES_SKIPPING_ULEB` uses a negative skip (`0xFFFFFFFFFFFFFFF0`). Important configuration is the full arm64 executable layout, segmented sections, dyld info tables, export trie, symbol table, and especially the bind opcode stream. Risk/study note: negative-skip handling is parser-sensitive and easy to mishandle as unsigned arithmetic.

## `sources/llvm-project/llvm/test/Object/Inputs/MachO/chained-fixups.yaml`
Purpose: fixture for Mach-O `LC_DYLD_CHAINED_FIXUPS` in a small arm64 dylib. Important visible config is the `__DATA.__data` pointer content, the `LC_DYLD_CHAINED_FIXUPS` command, the compact `__LINKEDIT` blob, and the paired `DXIL`-style? no, the paired symbol table/export metadata for `_p` and `_ext`. Study note: this is ABI-heavy binary data; the comments document its provenance from `clang`/`ld`, which matters when comparing hand-authored YAML to linker-produced fixup encodings.

## `sources/llvm-project/llvm/test/Object/Inputs/MachO/flat-reexport.yaml`
Purpose: fixture for a flat-namespace reexported symbol case in a Mach-O dylib. Important symbols/config are exported `_sym1`, reexported `_fputc`, `LC_DYLD_INFO_ONLY` export trie contents, and the `flags: 0x108004` flat-namespace style image attributes. Risk/study note: reexport semantics depend on export-trie flags rather than code content, so parser/printer bugs tend to be metadata-only.

## `sources/llvm-project/llvm/test/Object/Inputs/MachO/rebase-bind-table-trailing-opcode.yaml`
Purpose: regression fixture for dyld rebase/bind tables that end with effectively no-op `SET_TYPE_IMM(1)` opcodes instead of explicit `DONE`. Important visible config is the arm64 dylib layout plus the `RebaseOpcodes`, `BindOpcodes`, and `WeakBindOpcodes` sequences that deliberately omit terminal work opcodes. Study note: this models tolerant parser behavior at table boundaries and guards against over-strict end-of-stream assumptions.

## `sources/llvm-project/llvm/test/Object/Inputs/generate_zos_archive.py`
Purpose: generates z/OS archive fixtures programmatically, including valid and malformed EBCDIC archive/member/symbol-table encodings, instead of checking in opaque binaries. Important symbols/functions are `ASCII_TO_EBCDIC_TABLE`, `ascii_to_ebcdic`, `make_member_header`, `make_symtab`, `build_archive`, and CLI flags for malformed headers, truncated symbol tables, empty archives, and explicit member payloads; dependencies are only Python stdlib modules `argparse`, `struct`, `sys`, and `os`. Risk/study note: offsets and padding are computed in two passes because the `__.SYMDEF` body refers to member offsets; long names and even-byte padding are the key details to trace when studying failures.

## `sources/llvm-project/llvm/test/Object/Inputs/macho-invalid-fat-arch-size.yaml`
Purpose: minimal fat Mach-O fixture with one slice whose declared size is incompatible with the empty `Slices:` payload. Important fields are the fat header magic `0xCAFEBABE`, one `FatArch` entry, and `size: 32` at offset `0x20`. Study note: this is a negative input for size/bounds validation in fat-binary readers.

## `sources/llvm-project/llvm/test/Object/Inputs/solaris-nosymbols.yaml`
Purpose: tiny ELF64 relocatable input with no symbol table. Important configuration is only `EM_X86_64`, `ET_REL`, little-endian ELF64. Study note: this fixture exists to ensure consumers tolerate symbol-less ELF files.

## `sources/llvm-project/llvm/test/Object/Lanai/lit.local.cfg`
Purpose: lit gate for Lanai object tests. It marks the directory unsupported unless the `"Lanai"` target is built. Study note: pure test infrastructure.

## `sources/llvm-project/llvm/test/Object/Lanai/yaml2obj-elf-lanai-rel.yaml`
Purpose: verifies that `yaml2obj` can build a Lanai ELF32 relocation section covering several Lanai relocation kinds and that `llvm-readobj` prints them correctly. Important symbols are `.text`, global `main`, and relocation enums `R_LANAI_32`, `NONE`, `21`, `21_F`, `25`, `HI16`, `LO16`; integration is `yaml2obj` to `llvm-readobj -r`. Study note: this is essentially an enum coverage test for Lanai relocation printers/parsers.

## `sources/llvm-project/llvm/test/Object/Mips/elf-mips64-rel.yaml`
Purpose: round-trip test for complex MIPS64 RELA entries carrying primary/secondary/tertiary relocation types, addends, and a special symbol (`RSS_GP0`). Important config is the ELF64 MIPS header flags (`PIC`, `CPIC`, `NOREORDER`, `ARCH_64R2`), `.rela.text` entries like `R_MIPS_GPREL16/R_MIPS_SUB/R_MIPS_HI16`, GOT/CALL relocations, and the `.rodata`, `main`, and `printf` symbols. Risk/study note: multi-type MIPS relocations are one of the trickier ObjectYAML encodings, so this test is high value for both reader and writer fidelity.

## `sources/llvm-project/llvm/test/Object/Mips/lit.local.cfg`
Purpose: lit gate for Mips object tests. It skips the directory unless `"Mips"` is enabled in the configured targets. Study note: no object-format semantics here.

## `sources/llvm-project/llvm/test/Object/RISCV/elf-flags.yaml`
Purpose: checks ELF header flag round-tripping for RISC-V. Important visible flags are `EF_RISCV_RVC`, `EF_RISCV_FLOAT_ABI_DOUBLE`, `EF_RISCV_RVE`, and `EF_RISCV_TSO`, with `llvm-readobj` expected to print the combined value `0x1D` and `obj2yaml` to preserve flag order. Study note: this is a compact ABI flag-printer test rather than a section/content test.

## `sources/llvm-project/llvm/test/Object/RISCV/lit.local.cfg`
Purpose: lit gate for RISCV object tests. It marks them unsupported when `"RISCV"` is absent from `config.root.targets`. Study note: infrastructure only.

## `sources/llvm-project/llvm/test/Object/Wasm/bad-data-symbol.yaml`
Purpose: negative Wasm test ensuring data symbols in the linking section cannot point outside the containing data segment. Important config is one DATA segment of size 5 and a linking-section DATA symbol `foo` with `Offset: 42`; integration is `yaml2obj` piped to failing `llvm-objdump -s`. Study note: this guards bounds checking of linking metadata against segment contents.

## `sources/llvm-project/llvm/test/Object/Wasm/bad-metadata-version.yaml`
Purpose: negative Wasm test for unexpected linking-section metadata version. Important field is `Version: 0` in the `linking` custom section, while the checker expects version 2. Study note: a strict metadata-version gate prevents consumers from silently interpreting incompatible custom-section layouts.

## `sources/llvm-project/llvm/test/Object/Wasm/bad-relocation.yaml`
Purpose: negative Wasm test for relocation kind/symbol-kind mismatch. Important config is a DATA section relocation `R_WASM_FUNCTION_INDEX_LEB` that targets linking symbol index 0, but symbol 0 is a DATA symbol `foo`; integration is a failing `llvm-objdump -s`. Study note: this validates semantic checks beyond mere section parsing.

## `sources/llvm-project/llvm/test/Object/Wasm/invalid-file.yaml`
Purpose: hand-corruption test for malformed Wasm file structure after a minimal valid header is emitted. Important operations are shell `echo` appends that create three failure modes: truncated ULEB section size, oversized section length, and invalid section type `0x20`; integration is with failing `llvm-objdump -h`. Study note: the file is less about YAML content than about post-generation byte-level corruption paths.

## `sources/llvm-project/llvm/test/Object/Wasm/linked-namesec-with-linkingsec.yaml`
Purpose: verifies symbol naming precedence when both Wasm `linking` and `name` custom sections are present. Important config is a hidden FUNCTION symbol named `foo` in the linking section and a function-name entry `my_func_local_name` in the name section for a different index; `llvm-nm -P` must prefer the linking symbol name. Study note: this documents that the linker-oriented symbol table overrides debug/local naming for nm output.

## `sources/llvm-project/llvm/test/Object/Wasm/linked-symbol-table.yaml`
Purpose: tests Wasm symbol table rendering from exports in a linked-style module with imported function/global/memory and a defined table/global/function. Important outputs are `my_func_export`, `my_global_export`, and `my_table_export` with types `CODE`, `DATA`, and `TABLE`; integration is `yaml2obj` to `llvm-objdump -t`. Study note: it shows how export metadata gets surfaced as symbol-table entries even without an explicit linking custom section.

## `sources/llvm-project/llvm/test/Object/Wasm/relocs-and-producers.yaml`
Purpose: regression test for Wasm section-order validation, specifically allowing relocation sections to appear after the `producers` custom section as emitted by `yaml2obj`. Important config is a CODE section with relocations, a `linking` custom section carrying symbol `foo`, and a `producers` section naming `clang 9.0.0`. Study note: the semantic point is parser tolerance for valid-but-unexpected custom-section ordering.

## `sources/llvm-project/llvm/test/Object/X86/archive-symbol-table.s`
Purpose: checks archive symbol-table construction for ELF objects containing a weak undefined reference. Important symbols are global `foo` and weak undefined `bar`, with `llvm-ar` building the archive and `llvm-nm --print-armap` expected to include only `foo` in the archive map. Study note: this guards the rule that weak undefineds should not contribute archive index entries.

## `sources/llvm-project/llvm/test/Object/X86/lit.local.cfg`
Purpose: lit gate for X86 object tests. It depends on `"X86"` being in `config.root.targets`. Study note: infrastructure only.

## `sources/llvm-project/llvm/test/Object/X86/nm-coff.s`
Purpose: verifies that a weak symbol in COFF is reported as `WeakExternal` by `llvm-readobj`. Important visible code is the RIP-relative load from `foo`, `.weak foo`, and the expected symbol-table fields `Section: IMAGE_SYM_UNDEFINED (0)` and `StorageClass: WeakExternal (0x69)`. Study note: this is specifically about symbol metadata, not code generation.

## `sources/llvm-project/llvm/test/Object/X86/nm-macho.s`
Purpose: checks basic `llvm-nm -n` output for Mach-O local text symbols and common symbols. Important visible symbols are local `_f` at address 0 and common `_a` of size 4 declared with `.comm`. Study note: a tiny format-printer smoke test for Mach-O nm ordering and symbol-class letters.

## `sources/llvm-project/llvm/test/Object/X86/nm-print-size.s`
Purpose: exercises `llvm-nm --print-size` and SysV formatting across odd symbol-size cases. Important symbols are local `a` with explicit size `0xffffffffffffffff`, global `b` with zero size, common `c` of size 4, and absolute `d = 0xffffffffffffffff`; integration is `llvm-mc` to `llvm-nm` in two modes. Study note: the edge cases are negative-looking sizes and how absolute/common symbols report size/address separately.

## `sources/llvm-project/llvm/test/Object/X86/obj2yaml-dup-section-name.s`
Purpose: checks that `obj2yaml` disambiguates duplicate ELF section names produced by two COMDAT `.text.foo` sections and matching group/relocation sections. Important visible config is the use of `.section ...,"axG",@progbits,sym1,comdat` and the expected synthetic names like `'.text.foo (1)'` and `'.group (1)'`. Risk/study note: name disambiguation must stay consistent across section references (`Members`, `Info`) and symbol `Section` fields.

## `sources/llvm-project/llvm/test/Object/X86/obj2yaml-dup-symbol-name.s`
Purpose: regression test for duplicate symbol/section naming during `obj2yaml` emission. The only visible content is a relocation against `.text`, and the expected YAML must still emit a normal relocation `Symbol: .text` plus a symbol entry `Name: .text`. Study note: this guards collision handling between section names and symbol names.

## `sources/llvm-project/llvm/test/Object/X86/yaml2obj-elf-x86-rel.yaml`
Purpose: simple ELF32 i386 relocation test for `yaml2obj`. Important symbols/config are `.text`, global `main`, and one `R_386_32` relocation in `.rel.text`; integration is `yaml2obj` to `llvm-readobj -r`. Study note: this is the x86 analogue of several other architecture-specific relocation smoke tests.

## `sources/llvm-project/llvm/test/Object/multiple-sections.yaml`
Purpose: ensures `yaml2obj` and `llvm-readobj` tolerate multiple sections of the same logical type instead of treating them as duplicates/errors. Important visible section types are duplicated `SHT_SYMTAB`, `SHT_GNU_versym`, `SHT_GNU_verdef`, `SHT_GNU_verneed`, `SHT_LLVM_CALL_GRAPH_PROFILE`, and `SHT_LLVM_ADDRSIG`; integration is `llvm-readobj -a --cg-profile --addrsig`. Study note: this is a robustness test for section iteration code that must not assume uniqueness by type.

## `sources/llvm-project/llvm/test/Object/yaml2obj-elf-rel-noref.yaml`
Purpose: tests construction and printing of an ELF REL section whose relocation has no symbol reference. Important config is ARM ELF32 with `.rel.text` containing `R_ARM_V4BX` at offset `0xC` and no `Symbol` field, plus minimal `.text/.data/.bss/.ARM.attributes` symbols. Study note: the expected output prints `-` for the relocation target, which is the core behavior under test.

## `sources/llvm-project/llvm/test/Object/yaml2obj-elf-rel.yaml`
Purpose: broader REL and RELA construction test for big-endian MIPS ELF. Important visible config is `.rel.text` and `.rela.text` both targeting `.text`, mixed local/global symbols (`loc1`, `glob1`, `glob2`, `weak1`), and explicit addends in RELA; integration is `yaml2obj` to `llvm-readobj --sections -r`. Study note: section link/info defaults and symbol-table synthesis are part of what this test implicitly exercises.

## `sources/llvm-project/llvm/test/ObjectYAML/COFF/default-alignment.yaml`
Purpose: checks default alignment handling when YAML omits an explicit COFF section alignment. Important config is a single `.rdata` section with `IMAGE_SCN_CNT_INITIALIZED_DATA|IMAGE_SCN_MEM_READ` and byte `01`, and the expected `obj2yaml` output must preserve the section without adding noise. Study note: this is about writer defaults/canonicalization rather than relocation or symbol semantics.

## `sources/llvm-project/llvm/test/ObjectYAML/CodeView/sections.yaml`
Purpose: round-trip test for COFF sections carrying CodeView type-stream and global-hash payloads. Important visible structures are `.debug$T` with an `LF_TYPESERVER2` record and `.debug$H` with `GlobalHashes`, plus matching static section-definition symbols and header size checks from `llvm-objdump --section-headers`. Risk/study note: this covers nontrivial ObjectYAML schema for CodeView records, checksums, and section length computation.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/DomainMaskVectors.yaml`
Purpose: round-trip test for DXContainer PSV version 2 domain-shader vector-mask encodings with ViewID enabled. Important fields are `ShaderStage: 4`, `UsesViewID: 1`, `SigPatchConstOrPrimVectors: 7`, `SigInputVectors: 1`, `SigOutputVectors: [1,0,0,0]`, and the detailed `OutputVectorMasks`, `InputOutputMap`, and `PatchOutputMap`; integration is `yaml2obj | obj2yaml`. Study note: this is specifically about compact mask serialization, not DXIL bytecode.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/GeometryMaskVectors.yaml`
Purpose: analogous mask-vector test for geometry shaders. Important config is `ShaderStage: 2`, `OutputStreamMask: 3`, `UsesViewID: 1`, `SigInputVectors: 3`, `SigOutputVectors: [1,1,0,0]`, plus stream-specific output elements and corresponding output/input maps. Study note: the interesting ABI detail is that separate output streams produce separate vector-mask rows.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/HullMaskVectors.yaml`
Purpose: hull-shader PSV v2 mask-vector test with patch/primitive data and ViewID enabled. Important fields are `InputControlPointCount: 32`, `OutputControlPointCount: 16`, `SigPatchConstOrPrimVectors: 7`, `OutputVectorMasks: [0x4]`, `PatchOrPrimMasks: [0x800080]`, and `InputPatchMap`; integration is round-trip through ObjectYAML. Study note: this combines control-point IO with patch-constant masks, which is one of the denser PSV layouts.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/ILDB-ShaderKind-mismatch.yaml`
Purpose: negative DXContainer test ensuring `ILDB` and `DXIL` program headers agree on shader kind. Important fields are `DXIL.Program.ShaderKind: 4` versus `ILDB.Program.ShaderKind: 5`, and the expected failure message comes from `obj2yaml`. Study note: this is schema consistency validation across container parts, not binary parsing of payloads.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv0-ILDB.yaml`
Purpose: round-trip test for the oldest visible PSV runtime-info schema paired with an `ILDB` program part. Important fields are `Version: 0`, `ShaderStage: 5`, `ResourceStride: 16`, and two resources, one valid `Sampler` and one intentionally `Invalid`. Study note: this shows that PSV decoding is allowed without a `DXIL` part and that unknown/invalid resource kinds are preserved.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv0-amplification.yaml`
Purpose: PSV version 0 amplification-shader round-trip. Important fields are `ShaderStage: 14`, `PayloadSizeInBytes: 4092`, `ResourceStride: 16`, and the preserved resource list; integration is with a matching `DXIL.Program.ShaderKind: 14`. Study note: v0 carries only stage-specific runtime fields plus resource table, without later signature/vector metadata.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv0-compute.yaml`
Purpose: PSV v0 compute-shader coverage. Important fields are `ShaderStage: 5`, `MinimumWaveLaneCount`, `MaximumWaveLaneCount`, `ResourceStride: 16`, and the resource array. Study note: this is the baseline compute runtime-info shape before v1/v2 add more signature/thread fields.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv0-domain.yaml`
Purpose: PSV v0 domain-shader coverage. Important fields are `InputControlPointCount: 1024`, `OutputPositionPresent: 1`, and `TessellatorDomain: 2056`, paired with the common resource list. Study note: the large numeric enum values are deliberate round-trip inputs, not necessarily realistic shader settings.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv0-geometry.yaml`
Purpose: PSV v0 geometry-shader coverage. Important fields are `InputPrimitive: 1024`, `OutputTopology: 4096`, `OutputStreamMask: 2056`, and `OutputPositionPresent: 1`. Study note: like the other v0 files, this is mainly a schema-preservation test for runtime-info fields.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv0-hull.yaml`
Purpose: PSV v0 hull-shader coverage. Important fields are `InputControlPointCount`, `OutputControlPointCount`, `TessellatorDomain`, and `TessellatorOutputPrimitive`, all set to large explicit values and round-tripped through ObjectYAML. Study note: this file isolates stage-specific hull metadata before later PSV versions add ViewID/signature data.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv0-mesh.yaml`
Purpose: PSV v0 mesh-shader coverage. Important fields are `GroupSharedBytesUsed`, `GroupSharedBytesDependentOnViewID`, `PayloadSizeInBytes`, `MaxOutputVertices`, and `MaxOutputPrimitives`. Study note: mesh-stage runtime info is already richer than classic graphics stages even in version 0.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv0-pixel.yaml`
Purpose: PSV v0 pixel-shader coverage. Important fields are `DepthOutput: 7` and `SampleFrequency: 96`, with common wave/resource metadata. Study note: this is a small preservation test for pixel-specific runtime fields.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv0-vertex.yaml`
Purpose: PSV v0 vertex-shader coverage. Important fields are `ShaderStage: 1`, `OutputPositionPresent: 1`, and the v0 resource table. Study note: this is the minimal classic graphics-stage runtime-info case.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv1-amplification.yaml`
Purpose: PSV version 1 amplification-shader round-trip, adding signature/vector metadata over v0. Important fields are `UsesViewID: 0`, `SigInputVectors: 0`, `SigOutputVectors: [8,16,32,64]`, `RuntimeInfoSize: 36` in the expected output, and empty signature element arrays. Study note: v1 introduces fixed signature metadata even for stages that do not use it.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv1-compute.yaml`
Purpose: PSV v1 compute-shader coverage with vector/signature metadata. Important fields mirror the amplification case but for `ShaderStage: 5`; integration checks `RuntimeInfoSize: 36` and stable empty signature arrays. Study note: the test documents the v1 schema expansion without stage-specific extras.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv1-domain.yaml`
Purpose: PSV v1 domain-shader coverage. Important fields are `InputControlPointCount`, `OutputPositionPresent`, `TessellatorDomain`, `UsesViewID: 0`, `SigPatchConstOrPrimVectors: 0`, and empty `PatchOutputMap`. Study note: the expected runtime-info size shows the cost of v1 metadata even with empty mappings.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv1-geometry.yaml`
Purpose: PSV v1 geometry-shader coverage. Important fields are `InputPrimitive`, `OutputTopology`, `OutputStreamMask`, `MaxVertexCount`, and vector metadata with `SigOutputVectors: [8,16,32,64]`. Study note: it preserves large literal enum values and confirms the v1 geometry runtime layout.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv1-hull.yaml`
Purpose: PSV v1 hull-shader coverage. Important fields are hull control-point/tessellation values plus `SigPatchConstOrPrimVectors: 0` and empty `InputPatchMap`. Study note: this is the v1 hull layout baseline before v2 adds thread counts/resource-kind flags and v3 adds entry names.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv1-mesh.yaml`
Purpose: PSV v1 mesh-shader coverage. Important fields are mesh runtime values plus `SigPrimVectors: 128`, `MeshOutputTopology: 16`, and empty signature maps. Study note: the file shows how mesh stage introduces its own signature count field in v1.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv1-pixel.yaml`
Purpose: PSV v1 pixel-shader coverage. Important fields are `DepthOutput`, `SampleFrequency`, vector metadata, and `RuntimeInfoSize: 36`. Study note: empty signature arrays are still serialized explicitly.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv1-vertex.yaml`
Purpose: PSV v1 vertex-shader coverage. Important fields are `OutputPositionPresent: 1`, vector metadata, and the same v1 resource table shape. Study note: this is the simplest v1 graphics-stage reference.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv2-amplification.yaml`
Purpose: PSV version 2 amplification-shader coverage, adding thread-group dimensions and richer resource entries. Important fields are `NumThreadsX/Y/Z`, `ResourceStride: 24`, resource `Kind` and `Flags.UsedByAtomic64`, plus the same vector metadata as v1. Study note: v2 is where resource descriptors become semantically richer; watch the jump in `RuntimeInfoSize` to 48.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv2-compute.yaml`
Purpose: PSV v2 compute-shader coverage. Important fields are the added thread dimensions, `ResourceStride: 24`, and explicit resource `Kind`/flag serialization. Study note: this is the compute reference for the v2 schema.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv2-domain.yaml`
Purpose: PSV v2 domain-shader coverage. Important fields are domain-stage control-point/tessellation metadata plus `NumThreadsX/Y/Z`, `PatchOutputMap: []`, and rich resource descriptors. Study note: v2 applies thread fields even to non-compute stages in the schema under test.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv2-geometry.yaml`
Purpose: PSV v2 geometry-shader coverage. Important fields are geometry runtime values, `MaxVertexCount`, thread dimensions, and rich resource descriptors. Study note: the exact large numeric values are round-trip sentinels more than realistic shader limits.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv2-hull.yaml`
Purpose: PSV v2 hull-shader coverage. Important fields are hull stage control/tessellation values, thread dimensions, `InputPatchMap: []`, and 24-byte resource entries. Study note: this is the v2 hull schema baseline before entry-name support.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv2-mesh.yaml`
Purpose: PSV v2 mesh-shader coverage. Important fields are mesh runtime values, `SigPrimVectors: 128`, `MeshOutputTopology: 16`, thread dimensions, and rich resource descriptors. Study note: mesh is one of the densest v2 layouts and a useful reference for stage-specific field packing.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv2-pixel.yaml`
Purpose: PSV v2 pixel-shader coverage. Important fields are pixel stage values plus the v2 thread/resource extensions. Study note: even simple stages serve as regression coverage for the common v2 runtime-info serializer.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv2-vertex.yaml`
Purpose: PSV v2 vertex-shader coverage. Important fields are `OutputPositionPresent`, thread dimensions, `ResourceStride: 24`, and resource `Kind`/flags. Study note: this is the minimal v2 reference with all common extensions present.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv3-amplification.yaml`
Purpose: PSV version 3 amplification-shader coverage, adding an entry-name string table. Important fields are `EntryName: ASEntry`, `RuntimeInfoSize: 52`, and the expected emitted `StringTable` with offset 1, plus inherited v2 thread/resource fields. Study note: v3’s main ABI addition is indirection through the string table.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv3-compute.yaml`
Purpose: PSV v3 compute-shader coverage. Important fields are `EntryName: CSEntry`, string-table emission, thread dimensions, and the v2-style resource descriptors. Study note: this is the compute reference for entry-name serialization.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv3-domain.yaml`
Purpose: PSV v3 domain-shader coverage. Important fields are domain-stage metadata plus `EntryName: DSEntry`, empty `PatchOutputMap`, and string-table emission. Study note: the combination of stage-specific fields and shared string-table logic is the key integration point.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv3-geometry.yaml`
Purpose: PSV v3 geometry-shader coverage. Important fields are geometry-stage metadata, thread dimensions, `EntryName: GSEntry`, and string-table output. Study note: this is a direct continuation of the v2 geometry layout with one extra string-table-based field.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv3-hull.yaml`
Purpose: PSV v3 hull-shader coverage. Important fields are hull stage metadata, `EntryName: HSEntry`, empty `InputPatchMap`, and resource flags. Study note: the expected `Flags` indentation in FileCheck is also implicitly guarded here.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv3-mesh.yaml`
Purpose: PSV v3 mesh-shader coverage. Important fields are mesh runtime values, `EntryName: MSEntry`, thread dimensions, and string-table emission. Study note: this is the richest visible PSV schema in the work item.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv3-pixel.yaml`
Purpose: PSV v3 pixel-shader coverage. Important fields are pixel runtime values, `EntryName: PSEntry`, thread dimensions, and string-table output. Study note: useful as the simplest v3 example with a named entry point.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv3-vertex.yaml`
Purpose: PSV v3 vertex-shader coverage. Important fields are `EntryName: VSEntry`, resource flags including `UsedByAtomic64: true` on the intentionally `Invalid` resource, and the shared v3 string-table layout. Study note: the differing boolean on the second resource makes this file useful for flag round-trip coverage.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/RootSignature-Descriptor1.0.yaml`
Purpose: round-trip test for a root-signature v1.0 part containing one root descriptor parameter. Important fields are `Version: 1`, a single `CBV` parameter with `ShaderVisibility: Domain`, `ShaderRegister: 31`, `RegisterSpace: 32`, and root flags enabling input assembler layout while denying geometry-root access. Study note: version 1.0 descriptors do not carry the v1.1 descriptor flag bits.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/RootSignature-Descriptor1.1.yaml`
Purpose: v1.1 root-signature counterpart to the prior test. Important fields are `Version: 2` and the same single `CBV` parameter augmented with `DATA_STATIC_WHILE_SET_AT_EXECUTE: true`; integration is pure `yaml2obj`/`obj2yaml` round-trip. Study note: this isolates the schema delta between root-signature versions 1.0 and 1.1.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/RootSignature-DescriptorTable1.0.yaml`
Purpose: round-trip test for a v1.0 descriptor-table root parameter. Important fields are `ParameterType: DescriptorTable`, `NumRanges: 1`, a single `SRV` range with unbounded `NumDescriptors: -1`, explicit register/space/start offset, and computed `RangesOffset: 44` in the expected output. Study note: table/range offset calculation is part of the behavior under test.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/RootSignature-DescriptorTable1.1.yaml`
Purpose: v1.1 descriptor-table counterpart with descriptor-range flags enabled. Important fields are `Version: 2`, a single `SRV` range with `DATA_STATIC_WHILE_SET_AT_EXECUTE: true`, and the expected `RangesOffset: 44` / `StaticSamplersOffset: 68`. Study note: this validates both layout and 1.1-only range flag serialization.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/RootSignature-Flags.yaml`
Purpose: minimal root-signature flags round-trip with zero parameters and zero static samplers. Important fields are `Version: 2`, `RootParametersOffset: 24`, `StaticSamplersOffset: 24`, `Parameters: []`, and the two booleans `AllowInputAssemblerInputLayout` and `DenyGeometryShaderRootAccess`. Study note: this is the cleanest reference for header-only root-signature layout.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/RootSignature-Invalid-RootParameterOffset.yaml`
Purpose: negative test for validating the required root-parameter offset. Important field is the deliberately wrong `RootParametersOffset: 36` in an otherwise header-only v1.1 root signature; `yaml2obj` must reject it with a precise error. Study note: layout offsets are treated as semantically checked, not merely advisory metadata.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/RootSignature-Invalid-StaticSamplersOffset.yaml`
Purpose: negative test for computed static-sampler offset validation. Important config is a single SRV descriptor parameter but `StaticSamplersOffset: 0`, where the checker expects `48`. Study note: this guards internal size accounting for parameter payloads.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/RootSignature-MultipleParameters.yaml`
Purpose: exercises a multi-parameter root signature spanning constants, descriptors, and a descriptor table. Important visible items are two `Constants32Bit` parameters, one `SRV` root descriptor, one descriptor table with `DESCRIPTORS_STATIC_KEEPING_BUFFER_BOUNDS_CHECKS`, and the expected recomputed counts/offsets (`NumRootParameters: 4`, `StaticSamplersOffset: 140`, `RangesOffset: 116`). Risk/study note: although the input says `NumRootParameters: 3`, the actual parameter list has four entries; the round-trip expectation shows ObjectYAML canonicalizes to the real count.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/RootSignature-OptionalOffsets.yaml`
Purpose: verifies that omitted `RootParametersOffset` and `StaticSamplersOffset` are computed automatically for a mixed v1.1 root signature. Important fields are three parameters (constants, SRV descriptor, descriptor table), expected `RootParametersOffset: 24`, and expected `StaticSamplersOffset: 116` documented by the arithmetic comment. Study note: this is the reference for offset inference rules.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/RootSignature-StaticSamplerOffset1.0.yaml`
Purpose: validates static-sampler-offset computation for version 1.0 root parameter encodings. Important fields are three parameters spanning constants, CBV descriptor, and descriptor table, with expected `StaticSamplersOffset: 108` and root flags enabled. Study note: compare directly with the v1.1 file to see the 20-byte versus 24-byte descriptor-range layout difference.

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/RootSignature-StaticSamplerOffset1.1.yaml`
Purpose: validates static-sampler-offset computation for version 1.1 root parameter encodings. Important fields mirror the 1.0 case but use `Version: 2`, an `SRV` descriptor with `DATA_STATIC_WHILE_SET_AT_EXECUTE`, and a range with `DESCRIPTORS_STATIC_KEEPING_BUFFER_BOUNDS_CHECKS`; expected `StaticSamplersOffset` is `116`. Study note: this is the canonical example of the larger v1.1 descriptor and range payload sizes.

# Research: sources/gcc/gcc/common/config/riscv/riscv-ext-bitmask.def

**Purpose**  
Declares the extension-to-bit-position mapping used to build RISC-V Linux hwprobe feature-bit masks from parsed ISA extensions.

**Important APIs/Data Structures**  
The file is an X-macro list of `RISCV_EXT_BITMASK(name, groupid, bitpos)` entries. `riscv-common.cc` includes it to build `riscv_ext_bitmask_table[]`, preserving Linux hwprobe ordering and bit allocation.

**Control Flow**  
The file has no standalone runtime control flow. Its ordering matters because `riscv_minimal_hwprobe_feature_bits` iterates the generated table in declaration order and uses it to choose minimal covering feature bits.

**Dependencies**  
It depends on the includer defining `RISCV_EXT_BITMASK`. Semantically it depends on Linux hwprobe group/bit assignments and on the extension metadata in `riscv-common.cc`.

**Integration Points**  
Included directly into `riscv-common.cc` to support FMV dispatcher feature synthesis and any other consumers of `riscv_feature_bits`.

**Risks**  
Order and numbering are semantic, not cosmetic. A wrong group or bit position will corrupt runtime capability probing, while a wrong ordering can defeat the "minimal feature bits" strategy for older kernels.

**Test/Build Signals**  
Useful signals are compile-time inclusion success, FMV feature-bit tests, and cross-checks against Linux hwprobe documentation or runtime expectations for known ISA strings.

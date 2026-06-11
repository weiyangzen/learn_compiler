## `sources/llvm-project/llvm/lib/Analysis/models/x86SeedEmbeddingVocab100D.json`

This chunk is the tail of a large JSON vocabulary of x86 seed embeddings. It maps symbolic LLVM/X86 machine-code tokens to fixed-length numeric vectors, apparently 100-dimensional float embeddings. The file closes cleanly with top-level groups for instruction-like symbols, common operand classes, virtual register classes, and physical register classes.

Important visible symbols/configuration:
- Instruction/opcode keys include AVX/SSE-style forms such as `VROUNDPDYr`, `VRSQRTPSr`, `VSHUFPSrri`, `VSUBPDrr`, `VUCOMISSrr`, plus generic pseudo-like entries `V_SET0`, `V_SETALLONES`, `XCHG`, and `XOR`.
- `CommonOperands` contains embeddings for operand categories: `Immediate`, `MBB`, `FrameIndex`, `ConstantPoolIndex`, `JumpTableIndex`, `ExternalSymbol`, `GlobalAddress`, `RegisterMask`, `Metadata`, and `MCSymbol`.
- `VirtualRegisters` contains register-class embeddings such as `VIRT_REG_GR32`, `VIRT_REG_GR64`, `VIRT_REG_VR128`, `VIRT_REG_VR256`, `VIRT_REG_FR32`, `VIRT_REG_FR64`, and specialized x86 constraints like `*_NOREX`, `*_NOSP`, `*_ABCD`, `*_TC`, and subregister variants.
- `PhysicalRegisters` is represented here by a generic `PHY_REG` vector.

Dependencies/integration role:
- This is data, not executable code. Its consumers must parse JSON and expect stable keys with homogeneous vector lengths.
- The naming ties it to LLVM machine instruction vocabulary: opcodes, `MachineOperand`-style operand kinds, virtual register classes, and physical register abstraction.
- The likely integration point is an LLVM analysis/model feature extractor that converts machine IR tokens into numeric model inputs using these seed vectors.

Risks:
- The file is large and hand-review is impractical; malformed JSON, missing commas, truncated arrays, or inconsistent vector length would break model loading.
- Key names must match the compiler-side vocabulary exactly. Renaming opcodes/register classes or changing generated x86 instruction names without regenerating this file can silently degrade coverage.
- Numeric precision and ordering matter. Formatting-only rewrites or lossy regeneration could change model behavior.
- This chunk starts mid-entry, so earlier top-level structure and schema metadata are not visible; consumers should validate the complete file rather than relying on this partial view.

Study notes:
- Treat each map entry as an ABI-like contract between LLVM’s tokenization logic and the model.
- Validate invariants mechanically: JSON parse succeeds, every vector has length 100, all values are numeric, and required category names are present.
- For debugging model misses, compare emitted MIR/token names against keys in this vocabulary, especially instruction suffixes like `rm`, `rr`, `rri`, `Yr`, and `Yrm`.

## `sources/llvm-project/llvm/lib/Analysis/models/x86SeedEmbeddingVocab100D.json`

**Purpose:** Partial JSON data file containing an x86 instruction embedding vocabulary. The visible chunk maps instruction-like string keys to numeric vectors, apparently 100-dimensional float embeddings.

**Important symbols/configuration:** Visible keys include vector/scalar floating-point ops (`VDIVPD*`, `VMULPS*`, `VMAX*`, `VMIN*`), move/extract/insert ops (`VMOV*`, `VEXTRACT*`, `VINSERT*`), packed integer ops (`VPACK*`, `VPADD*`, `VPABSD*`), and variants distinguished by suffixes such as `rr`, `rm`, `mr`, `Y`, `_alt`, `to`, and `Lo`. Values are JSON arrays of decimal floats, mostly small signed values.

**Dependencies:** This is data-only JSON. Any dependency is external to this chunk: consumers need exact key names and consistent vector length. A strict JSON parser also depends on valid surrounding object syntax, which is not fully visible here.

**Integration role:** The file likely serves as a model vocabulary table for LLVM analysis code that embeds x86 opcodes/instruction identifiers into fixed-size numeric feature vectors. Visible names align with LLVM-style x86 instruction identifiers and memory/register operand variants.

**Risks:** The chunk starts and ends mid-file, so validity of the full JSON object cannot be confirmed. There is no visible schema, version, checksum, or dimensionality declaration. A malformed number, missing comma, duplicate key, or vector with the wrong length would be easy to miss in such a large generated file. Key-name drift between LLVM instruction definitions and this vocabulary would silently reduce model coverage unless validated elsewhere.

**Study notes:** Treat this file as generated model data, not hand-authored logic. The main things to verify when maintaining it are JSON validity, stable 100-float vector length per entry, opcode-name coverage, and consistency of suffix conventions for register/memory/vector-width variants.

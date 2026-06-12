# Research: sources/gcc/gcc/config/rs6000/rs6000-string.cc

## Purpose
`rs6000-string.cc` implements RS/6000-specific RTL expansion for block clear, block move, block compare, and string compare operations. Its job is to choose between inline GPR code, VSX/Altivec vector code, architecture-specific special cases, and library-call fallback paths based on size, alignment, endianness, and available CPU features.

## Important APIs/Data Structures
- Public expansion entry points exported through `rs6000-protos.h`:
  - `expand_block_clear`
  - `expand_block_move`
  - `expand_block_compare`
  - `expand_strn_compare`
- Major compare helpers:
  - `select_block_compare_mode`
  - `compute_current_alignment`
  - `do_load_for_compare`
  - `do_load_for_compare_from_addr`
  - `do_ifelse`
  - `do_isel`
  - `do_sub3`
  - `do_add3`
  - `do_and3`
  - `do_cmpb3`
  - `do_rotl3`
  - `do_load_mask_compare`
  - `do_overlap_load_compare`
  - `expand_compare_loop`
  - `expand_block_compare_gpr`
  - `generate_6432_conversion`
- String-compare helpers:
  - `expand_cmp_vec_sequence`
  - `emit_final_compare_vec`
  - `expand_strncmp_align_check`
  - `expand_strncmp_gpr_sequence`
  - `emit_final_str_compare_gpr`
- Move helpers:
  - `gen_lvx_v4si_move`
  - `gen_lxvl_stxvl_move`

## Control Flow
The file contains several independent expansion pipelines.

### `expand_block_clear`
1. Rejects variable-size clears and overly large inline expansions.
2. Chooses a chunk size based on target features and alignment (`16`, `8`, `4`, `2`, or `1` bytes).
3. Emits repeated zero stores using the selected mode, sometimes first normalizing awkward addresses into register-indirect form.
4. Returns `0` when the backend should fall back to generic code or a library routine such as `memset`.

### `expand_block_compare`
1. Rejects unsupported target combinations or alignment conditions early.
2. For non-constant lengths, delegates to `expand_compare_loop`, which builds an unrolled loop plus cleanup and possible `memcmp` fallback.
3. For constant lengths, decides between a vector/VSX path and a GPR path.
4. The vector path uses `expand_cmp_vec_sequence` and `emit_final_compare_vec` to compare 16-byte chunks and then isolate the first differing byte.
5. The GPR path uses `expand_block_compare_gpr`, possibly followed by `generate_6432_conversion` when a wider subtract result must be collapsed to `SImode` while preserving sign semantics.

### `expand_strn_compare`
1. Validates constant-length and alignment assumptions, then chooses vector or GPR comparison style.
2. For poorly aligned inputs it may emit page-crossing guards and branch directly to `strcmp`/`strncmp` calls instead of risking unsafe overlapping loads.
3. Inline comparison runs for a bounded prefix only; if that prefix is equal and the file still needs the rest of the string, it emits a library call for the remainder.
4. Cleanup logic computes the exact signed byte difference, either from vector comparison state or from `cmpb`-based GPR state.

### `expand_block_move`
1. Rejects variable-size moves and sizes above `rs6000_block_move_inline_limit`.
2. Chooses transfer width dynamically among MMA pair moves, VSX 16-byte moves, POWER10 length-based `lxvl/stxvl`, Altivec `lvx/stvx`, and plain GPR moves.
3. Buffers up to `MAX_MOVE_REG` loads/stores before emitting them, which helps when overlap constraints require staging through temporaries.

## Dependencies
- Target feature macros heavily shape behavior: `TARGET_ALTIVEC`, `TARGET_POWERPC64`, `TARGET_EFFICIENT_UNALIGNED_VSX`, `TARGET_P8_VECTOR`, `TARGET_P9_VECTOR`, `TARGET_P9_MISC`, `TARGET_MMA`, `TARGET_POWER10`, `STRICT_ALIGNMENT`, and endianness flags.
- The file relies on many recognizer-generated `gen_*` RTL constructors for byte-swap loads, compare helpers, vector compares, branches, and moves.
- It uses target hooks and backend services such as `targetm.slow_unaligned_access`, `rs6000_emit_dot_insn`, and built-in declarations for `memcmp`, `strcmp`, and `strncmp`.
- Profiling headers (`profile-count.h`, `predict.h`) are used to annotate emitted branches with probability metadata.

## Integration Points
- `rs6000-protos.h` declares the public expansion functions implemented here.
- These expanders are intended to be called from RS/6000 backend pattern expansion logic when GCC lowers block/string built-ins or mem/string RTL operations.
- The code deliberately falls back to library calls when inline heuristics, alignment, or target support do not justify local expansion.
- The generated RTL is designed to cooperate with later generic optimization, combine, reload, and final instruction selection.

## Risks
- The file is full of size/alignment/endianness-specific branches, so correctness depends on many small target-specific invariants.
- Several paths are performance heuristics rather than pure legality checks; changing inline limits or target feature predicates can shift code size and performance substantially.
- There are explicit bailouts for mixed 32-bit/64-bit corner cases, slow-unaligned targets, and page-boundary hazards, which shows the maintainers view those cases as fragile.
- The compare code must preserve the required `<0`, `==0`, `>0` semantics, not merely detect equality, so subtract-width conversion logic is easy to get wrong.

## Test/Build Signals
- The public expanders return `false`/`0` when they decline to optimize, which is an intentional integration signal to let generic GCC expansion or library calls take over.
- The file uses many `gcc_assert` checks on modes, alignment forms, and preconditions.
- Branches are annotated with `profile_probability`, which indicates these paths are meant to participate in normal optimizer cost modeling rather than being ad hoc fallback code.
- There is no embedded unit-test harness; realistic validation depends on backend build success plus code-generation tests that cover alignment, endian, vector, and library-fallback cases.

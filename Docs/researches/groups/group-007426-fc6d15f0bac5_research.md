## `sources/mold/third-party/xxhash/tests/sanity_test_vectors_generator.c`
Purpose: standalone generator for `sanity_test_vectors.h`, producing deterministic expected outputs for xxHash sanity tests across `XXH32`, `XXH64`, `XXH3` 64-bit/128-bit, secret-based variants, and `XXH3_generateSecret`.

Important symbols/configuration:
- `XXH_STATIC_LINKING_ONLY` and `XXH_IMPLEMENTATION` expose internal/static-linking APIs from `xxhash.h`.
- `PRIME32`, `PRIME64`, and `fillTestBuffer()` define the fixed pseudorandom byte stream; comments explicitly say this must not change.
- `SANITY_BUFFER_SIZE` is `4096 + 64 + 1`, large enough for tested input lengths and secret-offset cases.
- Structs `XSUM_testdata32_t`, `XSUM_testdata64_t`, `XSUM_testdata128_t`, and `XSUM_testdata_sample_t` define the serialized ABI of the generated header.

Dependencies:
- Includes `../cli/xsum_arch.h` and `../cli/xsum_os_specific.h` for `XSUM_*` typedefs.
- Uses public and semi-internal xxHash APIs from `../xxhash.h`, notably `XXH3_SECRET_SIZE_MIN`, `XXH3_SECRET_DEFAULT_SIZE`, and `XXH3_generateSecret`.

Integration role:
- Bridges implementation to regression tests by materializing known-good vectors instead of recomputing them inside each test.
- Secret-based generators intentionally derive secrets from the deterministic sanity buffer (`sanityBuffer + 7`) so test data stays reproducible.

Risks:
- Repeated TODOs show duplicated logic with other sanity-check sources; drift between generator and consumers is an obvious maintenance hazard.
- `fprintf()` uses `%d` for `XSUM_U32`-typed lengths and `%llX` for 64-bit values; portable enough for current assumptions, but tied to exact typedef widths.
- `fopen()` and `malloc()` are asserted rather than gracefully handled; acceptable for test tooling, not robust for production.
- `sampleIndex` is hard-coded and only safe because chosen `secretLen` values exceed the largest sampled offset.

Study notes:
- The generator pattern is simple: compute hash via `tvgen_*`, serialize via `fprintf_*`, annotate each emitted row with array index comments.
- `generate_sanity_test_vectors()` emits type definitions into the header before array contents, so the header is self-contained aside from required xxHash types.

## `sources/mold/third-party/xxhash/tests/unicode_lint.sh`
Purpose: shell lint that fails if any `.c` or `.h` files under selected xxHash source/test directories contain non-ASCII bytes.

Important symbols/configuration:
- `dirs=(./ ./cli ./tests ./tests/bench ./tests/collisions)` hard-codes scan scope.
- Intended entrypoint is `make lint-unicode`, not direct execution.
- Uses `grep -P -n "[^\x00-\x7F]"` to detect Unicode and `find ... -regex '.*\.\(c\|h\)$'` to select files.

Dependencies:
- Assumes Bash, `find`, `grep` with PCRE support, and `expr`.
- Relies on `BASH_SOURCE[0]` and `cd ${SCRIPT_DIR}/..` to normalize to the project root.

Integration role:
- Enforces an ASCII-only source policy for C headers/sources, likely to avoid encoding issues in toolchains and generated diffs.

Risks:
- `grep -P` is not universally available; portability is weaker on some platforms.
- Unquoted expansions like `cd ${SCRIPT_DIR}/..` and `find ${dir}` would be fragile with spaces, though repo paths likely avoid them.
- The script emits both matching lines and `file: FAIL` markers, which is useful but somewhat noisy.

Study notes:
- The control flow is deliberately minimal: accumulate a `pass` boolean, scan each directory, and exit `0` or `1`.
- This is policy tooling, not build logic; failures indicate style/compliance rather than semantic breakage.

## `sources/mold/third-party/xxhash/xxh3.h`
Purpose: compatibility shim for legacy code that still includes `xxh3.h` directly.

Important symbols/configuration:
- Defines `XXH_INLINE_ALL` before including `xxhash.h`, reproducing the old “header-only source inclusion” effect.
- Comments explicitly deprecate direct use and state `xxhash.h` is the supported interface.

Dependencies:
- Sole dependency is `xxhash.h`.

Integration role:
- Preserves source compatibility for downstream code written against earlier xxHash layouts without keeping a separate XXH3 implementation file.

Risks:
- Because it forces `XXH_INLINE_ALL`, inclusion can materially change code generation, binary size, and ODR behavior compared with plain `xxhash.h`.
- The comments warn future versions may emit warnings/errors or remove this file entirely; it is a transitional interface.

Study notes:
- There is no executable logic here; the file’s significance is build-time behavior and include compatibility.

## `sources/mold/third-party/xxhash/xxh_x86dispatch.c`
Purpose: x86/x86_64 runtime dispatcher for XXH3 long-input vectorized implementations, selecting scalar/SSE2/AVX2/AVX512 code paths at startup or lazily.

Important symbols/configuration:
- Hard-gated to x86 via preprocessor error.
- Feature toggles `XXH_DISPATCH_SCALAR`, `XXH_DISPATCH_AVX2`, and `XXH_DISPATCH_AVX512` auto-detect compiler support and can be overridden.
- `XXH_TARGET_SSE2`, `XXH_TARGET_AVX2`, `XXH_TARGET_AVX512` use per-function target attributes on GCC/clang-cl; MSVC falls back to plain declarations.
- `XXH_cpuid()` and `XXH_xgetbv()` are the hardware/OS capability probes.
- `XXH_featureTest()` returns a `XXH_VECTOR` enum value after checking CPUID leaves, SSE2, OSXSAVE, AVX2, and AVX512F support.
- `XXH_DEFINE_DISPATCH_FUNCS` macro generates per-ISA wrappers for long-hash/update internals.
- `XXH_kDispatch` / `XXH_kDispatch128` are static tables of selected function pointers; `XXH_g_dispatch` / `XXH_g_dispatch128` are the active tables.
- `XXH_setDispatch()` is marked constructor when supported, otherwise lazy initialization is done in public entrypoints.

Dependencies:
- Includes SIMD intrinsics headers conditionally.
- Defines `XXH_INLINE_ALL` and `XXH_X86DISPATCH` before including `xxhash.h`, so it depends on internal XXH3 helpers such as `XXH3_hashLong_*_internal`, `XXH3_accumulate_*`, `XXH3_scrambleAcc_*`, `XXH3_initCustomSecret_*`, `XXH3_kSecret`, and vector enum constants.

Integration role:
- Provides alternate exported APIs like `XXH3_64bits_dispatch()` and `XXH3_128bits_dispatch()` that preserve a generic binary while still using the best supported SIMD path at runtime.
- The corresponding header can macro-replace normal XXH3 names, making dispatch transparent to callers.

Risks:
- Build flags matter: file comments explicitly warn not to compile with globally enabled AVX/AVX2/AVX512, or the binary loses compatibility with older CPUs.
- Constructor availability affects initialization model; if constructors are unsupported, first-call lazy setup depends on null checks in wrappers.
- Uses inline assembly for CPUID/XGETBV and PIC-specific EBX preservation on 32-bit x86; this is performance-oriented but architecture/compiler-fragile code.
- Dispatch tables assume enum ordering matches table indices; assertions guard this, but it is a hard coupling to `xxhash.h`.

Study notes:
- Dispatch only affects long-path XXH3/XXH128 and update functions visible here; short-input logic still routes through generic `XXH3_*_internal`.
- The file is effectively an optional binary-distribution feature: one artifact, multiple ISA-specialized implementations.

## `sources/mold/third-party/xxhash/xxh_x86dispatch.h`
Purpose: public header for the x86 dispatcher, exposing dispatch entrypoints and optionally remapping standard XXH3 names to them.

Important symbols/configuration:
- Declares `XXH_featureTest()` plus dispatched 64-bit and 128-bit XXH3 APIs.
- `#ifndef XXH_DISPATCH_DISABLE_REPLACE` block undefines and redefines `XXH3_64bits`, `XXH3_64bits_withSeed`, `XXH3_64bits_withSecret`, `XXH3_64bits_update`, `XXH128`, `XXH3_128bits`, `XXH3_128bits_withSeed`, `XXH3_128bits_withSecret`, and `XXH3_128bits_update`.

Dependencies:
- Includes `xxhash.h` for types and base declarations.

Integration role:
- Lets consumers opt into runtime dispatch by including this header instead of just `xxhash.h`.
- Macro replacement keeps call sites unchanged while redirecting linkage to dispatcher-backed symbols.

Risks:
- Macro replacement is invasive: including order matters, and downstream code expecting raw `XXH3_*` identifiers may see unexpected remapping.
- `XXH128` is aliased specifically to `XXH3_128bits_withSeed_dispatch`, which matches xxHash naming conventions but is easy to miss when reading call sites.
- This header only makes sense when linked with `xxh_x86dispatch.c`; otherwise declarations/macros create unresolved symbol risk.

Study notes:
- This file is the build-time contract for the dispatcher mechanism; the `.c` file holds the runtime logic.

## `sources/mold/third-party/xxhash/xxhash.c`
Purpose: minimal translation unit that instantiates the implementation contained in `xxhash.h`.

Important symbols/configuration:
- `XXH_STATIC_LINKING_ONLY` exposes advanced declarations.
- `XXH_IMPLEMENTATION` causes `xxhash.h` to emit function definitions instead of declarations.

Dependencies:
- Sole dependency is `xxhash.h`.

Integration role:
- This is the canonical compiled-library path for xxHash when not using the header-only mode (`XXH_INLINE_ALL`).
- Centralizes generated code into one object file, which is important for stable linkage and avoiding duplicate definitions.

Risks:
- Almost all behavior is hidden in `xxhash.h`; compile options and macros at this inclusion site control the produced ABI/codegen.
- Because this TU is intentionally tiny, debugging build differences requires understanding preprocessor state rather than source structure here.

Study notes:
- Conceptually, `xxhash.c` is just an implementation switchboard: the real library body lives in the header, and this file chooses the compiled-library instantiation model.

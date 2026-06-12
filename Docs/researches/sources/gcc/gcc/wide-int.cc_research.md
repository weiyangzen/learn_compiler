# Research: sources/gcc/gcc/wide-int.cc

## Purpose
`wide-int.cc` is the core implementation of GCC’s arbitrary-precision integer machinery. It provides canonical storage, conversions, arithmetic, shifts, counting operations, rounding helpers, modular inverse support, debug dumping, and selftests for `wide_int`, `offset_int`, and `widest_int`.

## Important APIs/data structures
- Internal representation helpers:
  - `safe_uhwi`
  - `canonize`
  - `canonize_uhwi`
  - `wi_unpack`
  - `wi_pack`
- Construction/conversion:
  - `wi::from_array`
  - `wi::from_buffer`
  - `wi::to_mpz`
  - `wi::from_mpz`
- Arithmetic kernels:
  - `wi::mul_internal`
  - `wi::sub_large`
  - `wi::divmod_internal`
  - `divmod_internal_2`
- Bit/shift queries and transforms:
  - `wi::lshift_large`
  - `wi::lrshift_large`
  - `wi::arshift_large`
  - `wi::popcount`
  - `wi::clz`
  - `wi::clrsb`
  - `wi::ctz`
  - `wi::exact_log2`
  - `wi::floor_log2`
  - `wi::ffs`
  - `wi::only_sign_bit_p`
- Mask/number theory helpers:
  - `wi::round_down_for_mask`
  - `wi::round_up_for_mask`
  - `wi::mod_inv`
- Debug/selftest hooks:
  - `debug(const wide_int &)`, `debug(const widest_int &)` and pointer overloads
  - `wide_int_cc_tests()`

## Control flow
- The file starts by defining machine-size-dependent helper types and low-level macros for block sizing, sign masking, and half-wide operations.
- Canonicalization is central:
  - values are stored as `HOST_WIDE_INT` blocks;
  - `canonize` strips redundant sign-extension blocks while respecting declared precision;
  - many constructors and arithmetic kernels finish by canonicalizing.
- Conversion logic handles multiple boundaries:
  - `from_buffer` imports bytes according to target byte and word endianness;
  - `to_mpz` and `from_mpz` bridge GMP while preserving target precision and wrap/saturate behavior.
- Multiplication has several tiers:
  - trivial zero/one cases;
  - host fast paths using `umul_ppmm` or native host division when values fit;
  - general half-wide multiplication using unpacked arrays, optional signed correction, and explicit overflow tracking.
- Division uses similar stratification:
  - detect division-by-zero and signed-min-div-(-1) overflow;
  - use host arithmetic when operands fit;
  - otherwise normalize positive operands, unpack to half limbs, run `divmod_internal_2` (Knuth/Hacker’s Delight style), then repack and restore signs.
- Shift operations split into whole-block and subblock parts; right-shift logic is shared via `rshift_large_common`.
- Query helpers (`clz`, `clrsb`, `ctz`, `exact_log2`, `ffs`) carefully account for precision bits that do not fill a whole HWI block.
- Mask rounding helpers implement “next representable value under a sparse mask” semantics and are used by optimization logic elsewhere.
- The file ends with debug printers and a `CHECKING_P` selftest namespace. Selftests cover:
  - decimal and hex printing,
  - core arithmetic and comparison operators,
  - overflow reporting,
  - mask-rounding behavior,
  - a couple of mask/shifted-mask and `multiple_of_p` invariants.

## Dependencies
- Core GCC infrastructure: `coretypes.h`, `tree.h`, `tm.h`.
- Selftest support via `selftest.h`.
- GMP interop through `mpz_t` operations.
- Optional low-level arithmetic helpers from `longlong.h` on supported compilers/targets.
- Printing helpers from the companion print module are exercised by selftests.

## Integration points
- This is the implementation backbone for wide-int use across GCC’s optimizers, folding logic, range analysis, and back-end arithmetic.
- Companion interfaces live in `wide-int` headers elsewhere, while printing is split into [sources/gcc/gcc/wide-int-print.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/wide-int-print.cc).
- Tree conversions (`from_mpz`, `to_mpz`) directly integrate with front-end constant handling and generic fold logic.
- Debug and selftest hooks make this file a foundational correctness boundary for many higher-level passes.

## Risks
- Precision/sign semantics are subtle throughout; small mistakes in canonicalization or extension rules would cascade into miscompiles far outside this file.
- Multiple fast paths and fallback kernels must agree exactly on results and overflow classification.
- Endianness-sensitive `from_buffer` logic is an interoperability hotspot for target-specific bugs.
- Signed overflow handling is partly nuanced: some comments note that signed overflow-type classification is not fully implemented in every path.
- Large-precision stack buffers are conditionally replaced with `XALLOCAVEC`; mistakes in size math would be severe.

## Test/build signals
- Strongest signal in this set: `wide_int_cc_tests()` embeds substantial selftests under `CHECKING_P`.
- The file explicitly instantiates dump templates and exposes `debug(...)` overloads, so build failures often surface quickly when wide-int APIs change.
- Arithmetic kernels contain many special cases and assertions, making checking builds and selftests particularly valuable after refactors.

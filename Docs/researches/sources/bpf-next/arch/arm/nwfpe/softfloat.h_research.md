# Research: sources/bpf-next/arch/arm/nwfpe/softfloat.h

Source group: `group-000717-3980041ce5a4`
Grouped report: `Docs/researches/groups/group-000717-3980041ce5a4_research.md`

## `sources/bpf-next/arch/arm/nwfpe/softfloat.h`
Purpose: public interface and configuration header for the NWFPE SoftFloat implementation.

Important symbols/configuration: `FLOATX80` is enabled by `CONFIG_FPE_NWFPE_XP`; typedefs `float32`, `float64`, packed/aligned `floatx80`; rounding mode enums; tininess mode enum; exception flag enum reordered to match FPA11 bit layout, not the original SoftFloat ordering.

Dependencies: relies on kernel integer typedefs and on types/macros like `flag`, `bits32`, `bits64`, `int32`, `struct roundingData` coming from surrounding NWFPE headers.

Integration role: declares the callable software-FP ABI, plus inline helpers such as `extractFloat32Sign`, `float32_eq_nocheck`, `extractFloat64Sign`, and unsigned conversion prototypes consumed elsewhere in the emulator stack.

Risks: `floatx80` layout is ABI-sensitive and endian-conditional; the packed struct plus explicit padding means callers must match this exact representation. Comparison functions return `char`, not `bool`. The header exposes both exception-bit semantics and helper inlines, so any mismatch with `softfloat.c` is high impact.

Study notes: the exception enum comment explains a key local divergence from upstream SoftFloat. The `_nocheck` helpers intentionally skip NaN validation and are only safe when callers already filtered NaNs.

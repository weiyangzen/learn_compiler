# Research: sources/gcc/gcc/config/loongarch/loongarch-def.cc

## Purpose
This file defines the static property tables that describe LoongArch architectures, tuning presets, ABI minima, cache geometry defaults, alignment policies, and RTL cost data. It is the central data source that lets the rest of the LoongArch port convert enum codes into concrete machine properties.

## Important APIs/data structures
- Global string tables:
  - `loongarch_arch_strings`
  - `loongarch_tune_strings`
  - `loongarch_isa_base_strings`
  - `loongarch_isa_ext_strings`
  - `loongarch_abi_base_strings`
  - `loongarch_abi_ext_strings`
  - `loongarch_cmodel_strings`
- Global preset tables:
  - `loongarch_cpu_default_isa`
  - `loongarch_cpu_cache`
  - `loongarch_cpu_align`
  - `loongarch_cpu_rtx_cost_data`
  - `loongarch_cpu_issue_rate`
  - `loongarch_cpu_multipass_dfa_lookahead`
  - `abi_minimal_isa`
- Helper constructors `la464_cache()`, `la464_align()`, and `la664_align()`.
- `loongarch_rtx_cost_data::loongarch_rtx_cost_data()`: default cost-model constructor.
- `const loongarch_rtx_cost_data loongarch_rtx_cost_optimize_size`: size-optimized cost profile.

## Control flow
There is no dynamic algorithmic control flow beyond static initialization. The file builds a series of `loongarch_def_array` tables through chained `.set(...)` calls. Architecture presets assign base ISA, FPU, SIMD, and evolution bitmasks. Tuning presets assign cache models, alignment directives, issue rates, DFA lookahead, and optional cost overrides. ABI minima are represented as a matrix indexed first by ABI base and then by ABI extension, yielding the minimum ISA required to support each ABI.

The only executable code is the default constructor for `loongarch_rtx_cost_data`, which seeds baseline latency/cost assumptions for arithmetic, control-flow, and memory-related scheduling decisions before per-tune overrides are applied.

## Dependencies
- Shared enum and struct declarations from `loongarch-def.h`.
- String constants from `loongarch-str.h`.
- Tuning structure definitions from `loongarch-tune.h` through the header chain.
- GCC cost macros such as `COSTS_N_INSNS` and target types from `tm.h`/`rtl.h`.
- Option mask symbols like `OPTION_MASK_ISA_DIV32` used in evolution-bearing ISA presets.

## Integration points
- Consumed by frontend macro emission, driver option normalization, native CPU probing, and backend scheduling/cost logic.
- Acts as the canonical mapping between enum codes and user-facing option spellings, which keeps driver self-spec rewriting and diagnostics consistent.
- Native probing in `loongarch-cpu.cc` mutates selected entries in `loongarch_cpu_default_isa` and `loongarch_cpu_cache` for `*_NATIVE` cases.
- ABI validation and option-override logic can use `abi_minimal_isa` to ensure requested ABI/ISA combinations are legal.

## Risks
- The file is data-dense and cross-coupled to many enums. Adding or reordering enum values without updating every table can produce subtle misconfiguration instead of immediate failures.
- `ARCH_NATIVE` and `TUNE_NATIVE` are only partially initialized here because native probing patches them later; consumers must know whether they are reading pre- or post-probe state.
- Evolution feature defaults are manually duplicated in architecture presets. If generated evolution metadata changes, these presets can drift.
- Global mutable tables simplify integration but make side effects from native probing and option overrides more difficult to reason about.

## Test/build signals
- Driver and frontend tests that inspect normalized option names or builtin macros depend on these string tables being correct.
- Backend scheduling and cost-related benchmarks/tests indirectly validate issue-rate, lookahead, alignment, and cost presets.
- Build success confirms the property structures still match the declarations in `loongarch-def.h`, but semantic correctness depends on target-specific tests and performance validation.

# Research: sources/gcc/gcc/config/nds32/nds32-opts.h

## Purpose
This header centralizes NDS32 target-option constants and enum definitions. It provides the symbolic vocabulary used by option parsing and backend policy code to describe ISA generation, CPU model, code model, multiply behavior, register-port configuration, ABI selection, FPU register count, and default target constants such as cache-block and ISR-vector sizing.

## Important APIs/Data Structures
- Macros:
  - `NDS32_DEFAULT_CACHE_BLOCK_SIZE`
  - `NDS32_DEFAULT_ISR_VECTOR_SIZE`
- Enums used as compact option domains:
  - `enum nds32_arch_type`: `ARCH_V2`, `ARCH_V3`, `ARCH_V3J`, `ARCH_V3M`, `ARCH_V3F`, `ARCH_V3S`
  - `enum nds32_cpu_type`: `CPU_N6`, `CPU_N7`, `CPU_N8`, `CPU_E8`, `CPU_N9`, `CPU_N10`, `CPU_GRAYWOLF`, `CPU_N12`, `CPU_N13`, `CPU_SIMPLE`
  - `enum nds32_cmodel_type`: `CMODEL_SMALL`, `CMODEL_MEDIUM`, `CMODEL_LARGE`
  - `enum nds32_ict_model_type`: `ICT_MODEL_SMALL`, `ICT_MODEL_LARGE`
  - `enum nds32_mul_type`: `MUL_TYPE_FAST_1`, `MUL_TYPE_FAST_2`, `MUL_TYPE_SLOW`
  - `enum nds32_register_ports`: `REG_PORT_3R2W`, `REG_PORT_2R1W`
  - `enum abi_type`: `NDS32_ABI_V2`, `NDS32_ABI_V2_FP_PLUS`
  - `enum float_reg_number`: `NDS32_CONFIG_FPU_0` through `NDS32_CONFIG_FPU_7`

## Control Flow
- This file contains no executable control flow.
- Its impact is indirect: code elsewhere stores these enum values in target-option state, compares them in conditionals, and derives backend behavior from them.
- The macro `NDS32_DEFAULT_ISR_VECTOR_SIZE` is the only expression-like item here; it encodes a target-feature-dependent default using `TARGET_ISA_V3`.

## Dependencies
- Preprocessor availability of `TARGET_ISA_V3` for computing the default ISR vector size.
- Backend option parsing and target-state code that includes this header and treats the enums as canonical option values.
- Other NDS32 backend modules that branch on architecture, code-model, ICT-model, ABI, or FPU configuration state derived from these enums.

## Integration Points
- This header is a schema for NDS32 option state shared across the backend.
- `nds32-isr.cc` clearly aligns with the ISR-vector-size constants exposed here, and other NDS32 backend files are expected to consume the architecture/code-model/ABI enums when deciding expansion and emission strategies.
- The distinction between normal code model and ICT model in separate enums mirrors the addressing/legalization logic used by the NDS32 backend for ordinary references versus indirect-call-table references.

## Risks
- The header is simple, but it is foundational: changing enum ordering or inserting values in the middle can silently break any code that persists or compares raw enum integers.
- The comment above `nds32_ict_model_type` duplicates the code-model wording, which suggests minor documentation drift and could confuse future maintenance.
- `NDS32_DEFAULT_ISR_VECTOR_SIZE` depends on a target macro at include time; misuse in the wrong compilation context could produce surprising defaults.

## Test/Build Signals
- Build-time type checking is the main signal here: consumers must compile against these enum names and macro definitions.
- There are no local assertions or diagnostics.
- Practical validation comes from option-parsing tests and backend behavior tests that exercise different architecture, CPU, code-model, ABI, and FPU configurations.

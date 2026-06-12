# Research: sources/gcc/gcc/common/config/loongarch/loongarch-common.cc

**Purpose**  
Defines LoongArch target-common defaults for GCC option processing. The file only contributes an optimization-default table and publishes the `targetm_common` hook object.

**Important APIs/Data Structures**  
`default_options loongarch_option_optimization_table[]` enables asynchronous unwind tables, section anchors, `-free`, and scheduler pressure at specific optimization levels. `gcc_targetm_common targetm_common = TARGETM_COMMON_INITIALIZER` exports the filled common-hook table.

**Control Flow**  
There is no runtime control flow beyond GCC reading the static optimization table during option initialization. The file works by rebinding `TARGET_OPTION_OPTIMIZATION_TABLE` before instantiating `targetm_common`.

**Dependencies**  
Depends on GCC common-target headers plus `opts.h`, `flags.h`, and `diagnostic-core.h` for option IDs and shared hook definitions.

**Integration Points**  
Integrates with GCC's target option setup through `TARGET_OPTION_OPTIMIZATION_TABLE`. The resulting `targetm_common` instance is the entry point consumed by generic option code.

**Risks**  
Behavior is simple, but any wrong default here silently shifts optimization behavior for all LoongArch builds. The defaults also assume unwind tables and scheduler pressure are broadly beneficial.

**Test/Build Signals**  
No local tests or diagnostics exist in the file. Build confidence comes from successful compilation of the LoongArch target and option-default regression coverage elsewhere in GCC.

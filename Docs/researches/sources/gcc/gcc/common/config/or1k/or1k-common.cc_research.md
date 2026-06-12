# Research: sources/gcc/gcc/common/config/or1k/or1k-common.cc

**Purpose**  
Provides OpenRISC common optimization defaults in GCC's target-common layer.

**Important APIs/Data Structures**  
`or1k_option_optimization_table[]` enables `-fsection-anchors` starting at `-O1`. `targetm_common` exports that table through `TARGET_OPTION_OPTIMIZATION_TABLE`.

**Control Flow**  
No functions exist; GCC reads the static defaults by optimization level during option setup.

**Dependencies**  
Depends on common-target infrastructure and shared option identifiers.

**Integration Points**  
Only influences generic optimization-default processing for the OR1K backend.

**Risks**  
Small local risk. The main impact is whether section anchors remain consistently beneficial across OR1K code models and assemblers.

**Test/Build Signals**  
Practical signals are OR1K build success and codegen or size regressions tied to `-fsection-anchors` defaults.

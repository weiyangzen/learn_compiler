# Research: sources/gcc/gcc/common/config/rs6000/rs6000-common.cc

**Purpose**  
Defines IBM RS/6000 and PowerPC common-target behavior for optimization defaults, option initialization, option normalization, and split-stack support policy.

**Important APIs/Data Structures**  
`rs6000_option_optimization_table[]` enables early wide-type splitting, scheduler pressure, `-free`, small-loop unrolling, disables register renaming, and adjusts a copy-BB growth parameter. `rs6000_option_init_struct` sets Darwin errno-math behavior, enables section anchors for non-Mach-O, and enables asynchronous unwind tables on ELF. `rs6000_handle_option` normalizes TOC-related flags, debug mask parsing, relocatable modes, long-double size validation, and ABI-specific long-double requirements. `rs6000_supports_split_stack` encodes a glibc/version/ABI gate for `-fsplit-stack`.

**Control Flow**  
Option initialization happens first through `TARGET_OPTION_INIT_STRUCT`. Individual options then pass through `rs6000_handle_option`, which performs multi-branch normalization and diagnostics, including tokenizing `-mdebug=` comma lists and applying inversion prefixes. Split-stack queries use a simple predicate that checks glibc version macros, 64-bit mode, and ELF format.

**Dependencies**  
Uses GCC diagnostics and option infrastructure plus many RS/6000-specific macros such as `OPTION_MASK_MINIMAL_TOC`, `TARGET_USES_SYSV4_OPT`, `TARGET_MACHO`, `DEFAULT_ABI`, and long-double ABI settings.

**Integration Points**  
This file is the shared policy layer between generic option processing and RS/6000 backend state. It influences code-generation defaults, user-visible diagnostics, and runtime compatibility gating for split-stack support.

**Risks**  
The handler encodes platform-conditional behavior with many target macros, so configuration drift is the main hazard. The `-mdebug=` parser is permissive but string-based, making typo handling and future mask extension easy to get wrong.

**Test/Build Signals**  
Important signals are option parsing tests for TOC modes, long-double mode validation, `-mdebug=` parsing, split-stack gating on supported and unsupported targets, and codegen regression coverage for changed optimization defaults.

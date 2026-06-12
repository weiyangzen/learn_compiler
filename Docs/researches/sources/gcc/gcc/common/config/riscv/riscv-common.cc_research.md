# Research: sources/gcc/gcc/common/config/riscv/riscv-common.cc

**Purpose**  
This is the main RISC-V common-target implementation for GCC. It parses and canonicalizes ISA strings, maps extensions to internal option bits, validates `-march/-mcpu/-mtune` inputs, computes multilib selection, exposes valid option values, and installs optimization defaults.

**Important APIs/Data Structures**  
Key structures are `riscv_ext_info_t` for extension metadata, `riscv_subset_t` and `riscv_subset_list` for parsed ISA subsets, `riscv_ext_flag_table_t` and `riscv_extra_ext_flag_table_t` for mapping extensions to `gcc_options` and `cl_target_option` bitfields, `riscv_ext_bitmask_table_t` for Linux hwprobe feature-bit generation, and `riscv_multi_lib_info_t` for multilib candidates. Important entry points include `riscv_subset_list::parse`, `finalize`, `to_string`, `match_score`, `riscv_set_arch_by_subset_list`, `riscv_parse_arch_string`, `riscv_handle_option`, `riscv_compute_multilib`, `riscv_get_valid_option_values`, `riscv_minimal_hwprobe_feature_bits`, and `riscv_arch_help`.

**Control Flow**  
The central flow is `riscv_subset_list::parse`: profile strings are expanded, base ISA is parsed, then single-letter and multi-letter extensions are consumed, versioned, ordered, and finalized. Finalization repeatedly adds implied extensions, then synthesizes combined extensions and checks conflicts such as `z*inx` vs. floating-point, rv32/rv64-only subsets, and vector conflicts with `xtheadvector`. Option handling routes `-march` through ISA parsing when it is not a known CPU and uses `-mcpu` only for CPU lookup/validation. Multilib selection parses `MULTILIB_SELECT`, builds parsed subset lists for candidates, scores them against the requested ABI and ISA subset relation, then optionally rejects the build later via `riscv_multi_lib_check` if no compatible library exists.

**Dependencies**  
Depends heavily on generated or adjacent RISC-V description files: `riscv-ext.def`, `riscv-profiles.def`, `riscv-cores.def`, and `riscv-ext-bitmask.def`, plus declarations from `riscv-protos.h` and `riscv-subset.h`. It also uses standard library containers, GCC diagnostics, switch tables, and target option bitfields.

**Integration Points**  
This file is the shared contract between front-end option decoding and the RISC-V backend's internal feature flags. It also integrates with function multiversioning through Linux hwprobe feature bits, command-line help through `riscv_arch_help`, multilib directory resolution via `TARGET_COMPUTE_MULTILIB`, and generic option completion through `TARGET_GET_VALID_OPTION_VALUES`.

**Risks**  
The file has several risk surfaces: ISA parsing rules are complex and stateful, implied and combined extensions depend on metadata consistency, canonical string emission is conditioned on assembler capability macros, and multilib selection mixes command-line precedence with subset scoring. Subtle bugs here can cause silent miscompilation, wrong ABI/library selection, or mismatched feature bits for FMV dispatchers.

**Test/Build Signals**  
Strong signals would include parser tests for valid and invalid `-march` strings, canonicalization checks, CPU and tune lookup tests, multilib selection coverage, Linux hwprobe feature-bit checks, and integration tests that compare emitted target flags with expected extension sets. Successful compilation of this file also depends on the generated `.def` metadata staying internally consistent.

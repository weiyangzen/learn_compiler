# Research: sources/binutils-gdb/gdb/ppc-sysv-tdep.c

Source group: `group-000337-ad0454975c37`
Grouped report: `Docs/researches/groups/group-000337-ad0454975c37_research.md`

## `sources/binutils-gdb/gdb/ppc-sysv-tdep.c`
- Purpose: core SysV ABI implementation for PowerPC function calls and return values, covering 32-bit SysV, 64-bit ELFv1/ELFv2, vector ABIs, OpenCL ABI, soft-float, decimal float, and hidden return buffers.
- Important symbols/config:
  - `ppc_sysv_use_opencl_abi`: opt-in based on `DW_CC_GDB_IBM_OpenCL`.
  - `ppc_sysv_abi_push_dummy_call`: 32-bit argument marshalling into GPR/FPR/vector regs and stack, including GCC-vs-ABI quirks.
  - `do_ppc_sysv_return_value`, `ppc_sysv_abi_return_value`, `ppc_sysv_abi_broken_return_value`: 32-bit return handling with toggles for GCC’s historical misalignment bug.
  - `convert_code_addr_to_desc_addr`: ELFv1 helper mapping code addresses back to function descriptors.
  - `ppc64_aggregate_candidate` / `ppc64_elfv2_abi_homogeneous_aggregate`: classify ELFv2 homogeneous aggregates.
  - `ppc64_sysv_abi_push_param`, `ppc64_sysv_abi_push_dummy_call`, `ppc64_sysv_abi_return_value`: 64-bit ABI implementation with descriptor/TOC handling and homogeneous aggregate/vector cases.
  - `ppc_sysv_get_return_buf_addr`: uses DWARF `DW_OP_entry_value` / call-site info to recover hidden struct-return buffer addresses.
- Dependencies: generic type/value/regcache APIs, `target_float_convert`, DWARF/call-site machinery, language traits, PPC arch state in `ppc_gdbarch_tdep`.
- Integration role: this is the cross-OS ABI core that Linux/NetBSD/OpenBSD tdep files select or wrap.
- Risks:
  - Very dense decision tree across scalar/vector/decimal/complex/OpenCL/soft-float/ELFv1/ELFv2 cases.
  - Many comments explicitly document compiler non-conformance; behavior is intentionally a blend of ABI spec and GCC reality.
  - Structure passing/returning depends on padding/alignment rules and dynamic-length exclusions.
- Study notes: split reading into four passes: 32-bit call setup, 32-bit return logic, 64-bit call setup, 64-bit return logic. The homogeneous aggregate helpers are the key ELFv2-specific branch point.

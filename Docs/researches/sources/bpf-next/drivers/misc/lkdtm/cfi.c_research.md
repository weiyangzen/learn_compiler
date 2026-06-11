# Research: sources/bpf-next/drivers/misc/lkdtm/cfi.c

Source group: `group-002305-c381ad6b654a`
Grouped report: `Docs/researches/groups/group-002305-c381ad6b654a_research.md`

## `sources/bpf-next/drivers/misc/lkdtm/cfi.c`
- Purpose: LKDTM Control Flow Integrity test category covering forward-edge indirect-call CFI and backward-edge return-address protections.
- Important symbols:
  - Forward-edge helpers: `lkdtm_increment_void()`, `lkdtm_increment_int()`, `lkdtm_indirect_call()`, test `lkdtm_CFI_FORWARD_PROTO()`.
  - Backward-edge machinery: `set_return_addr_unchecked()`, `set_return_addr()`, `lkdtm_CFI_BACKWARD()`.
  - Category export: `crashtypes[]`, `cfi_crashtypes`.
- Dependencies/integration:
  - Tied to compiler and arch protections: `CONFIG_CFI`, `CONFIG_ARM64_PTR_AUTH_KERNEL`, `CONFIG_SHADOW_CALL_STACK`, BTI/PAC attributes, and architecture-specific frame layout assumptions.
- Risks:
  - Backward-edge test depends on stack-frame structure and return-address placement; compiler or ABI shifts can invalidate the heuristic.
  - PAC/SCS disabling attributes are intentionally used to manufacture a gadget-like primitive.
- Study notes:
  - Forward-edge test is a prototype mismatch via indirect call.
  - Backward-edge test compares unchecked return-address rewriting with a protected path to show whether PAC/SCS block control-flow redirection.

# Research: sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_prototype.h

Source group: `group-002489-2ab8b0182385`
Grouped report: `Docs/researches/groups/group-002489-2ab8b0182385_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_prototype.h`
- Purpose: central declaration header for shared i40e code, exposing Admin Queue, NVM, PHY, VSI, switch, bandwidth, DDP, and helper APIs used across the driver.
- Important symbols: large AQ surface such as `i40e_asq_send_command*()`, `i40e_aq_request_resource()`, `i40e_aq_read_nvm()`, and `i40e_aq_update_nvm()`; exported NVM entry points `i40e_init_nvm()`, `i40e_read_nvm_buffer()`, `i40e_nvmupd_command()`; inline helpers `i40e_virtchnl_link_speed()`, `i40e_is_aq_api_ver_ge/lt()`, and `i40e_is_fw_ver_ge/lt/eq()`.
- Dependencies: includes `<linux/ethtool.h>`, `<linux/avf/virtchnl.h>`, `i40e_debug.h`, and `i40e_type.h`, so it depends on kernel networking types plus the driver’s core hardware/type definitions.
- Integration role: this is the interface contract between the hardware-facing shared code and the rest of the PF/VF driver; it makes the NVM and AdminQ routines in `i40e_nvm.c` callable from other translation units and provides version/link-speed conversion helpers for upper layers.
- Risks: ABI drift here is expensive because most functions are cross-file entry points; several APIs expose raw pointers and buffer sizes with little type refinement, so misuse is easy; the parameter name `int *errno` in `i40e_nvmupd_command()` is legal C but easy to confuse with the libc/global concept.
- Study notes: this file is best read as the driver’s public internal API map. The NVM prototypes line up directly with `i40e_nvm.c`, while the inline helpers show which firmware/API version checks are expected to be cheap and header-only.

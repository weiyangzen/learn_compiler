# Research: sources/bpf-next/include/linux/usb/func_utils.h

Source group: `group-003820-e9cb1968c80b`
Grouped report: `Docs/researches/groups/group-003820-e9cb1968c80b_research.md`

## `sources/bpf-next/include/linux/usb/func_utils.h`
Purpose: USB gadget-function utility helpers, mostly for variable-length allocation layout and endpoint request allocation. Important symbols are the `vla_group` / `vla_item` / `vla_item_with_sz` / `vla_ptr` macros with overflow checking via `array_size()` and `check_add_overflow()`, plus `alloc_ep_req()` and `free_ep_req()`. Dependencies include gadget core and overflow helpers; integration role is safer buffer packing and request lifecycle management in function drivers. Risk: the VLA macros silently set group state to `SIZE_MAX` on overflow, so callers must honor `vla_group_size()` before allocating.

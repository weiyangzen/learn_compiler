# Research: sources/bpf-next/drivers/usb/gadget/functions.c

Source group: `group-003420-38763599e2b9`
Grouped report: `Docs/researches/groups/group-003420-38763599e2b9_research.md`

## `sources/bpf-next/drivers/usb/gadget/functions.c`
- Purpose: provides the generic USB gadget function registry and factory helpers for function instances and functions.
- Important symbols: global `func_list`; `usb_get_function_instance()`, `usb_get_function()`, `usb_put_function_instance()`, `usb_put_function()`, `usb_function_register()`, `usb_function_unregister()`.
- Dependencies/integration: legacy gadgets and configfs-backed gadgets both depend on this to obtain function instances by name (`"acm"`, `"mass_storage"`, `"uvc"`, etc.); can autoload modules through `request_module("usbfunc:%s", name)`.
- Risks: name collisions are only prevented at registration time; successful `try_module_get()` must be balanced by `usb_put_function_instance()` even when later setup fails.
- Study notes: `usb_get_function()` only calls the function driver’s `alloc_func`; instance lifetime and function lifetime are separate.

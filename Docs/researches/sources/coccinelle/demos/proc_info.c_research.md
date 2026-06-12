# Research: sources/coccinelle/demos/proc_info.c

## Purpose
A kernel-style demo centered on `usb_storage_proc_info` and the host template that references it. It provides a realistic example of procfs formatting logic and table-based callback registration.

## Important APIs/Data Structures
- Concrete call/definition surface includes `main`, `usb_storage_proc_info`, `scsi_host_hn_get`, `scsi_host_put`, `SPRINTF`, `sprintf`, `DO_FLAG`, `usb_storage_info`.
- Named record types appearing in the file include `us_data`, `Scsi_Host`, `SHT`.
- Preprocessor symbols defined locally include `DO_FLAG`.

## Control Flow
`usb_storage_proc_info` validates direction, resolves `hostptr`, unwraps `us`, formats several lines and flag names into the output buffer, then computes the proper slice to return. `usb_storage_info` calls into it, and `usb_stor_host_template` wires both callbacks into a struct initializer.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `usb_storage_proc_info`, `scsi_host_hn_get`, `scsi_host_put`, `SPRINTF`, `sprintf`, `DO_FLAG`, `usb_storage_info`.

## Integration Points
The file integrates as one small input in the Coccinelle demos tree and is typically paired with a `.cocci` rule, parser mode, or scripting backend that demonstrates one focused behavior.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.

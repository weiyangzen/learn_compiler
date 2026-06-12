# Research: sources/coccinelle/demos/demo_rule9/scsiglue.c

## Purpose
Provides a USB mass-storage SCSI glue-layer excerpt for demo rule 9, emphasizing queueing and reset-state transitions.

## Important APIs/Data Structures
declared types: `Scsi_Host`, `SHT`, `us_data`, `usb_interface`, `usb_stor_scsi_sense_hdr`, `usb_stor_scsi_sense_hdr_10` functions/call targets: `usb_storage_info`, `usb_storage_detect`, `sprintf`, `kmalloc`, `strlen`, `strcpy`, `scsi_register`, `usb_ifnum_to_if`, `scsi_set_device`, `kfree` includes: `scsiglue.h`, `usb.h`, `debug.h`, `transport.h`, `linux/slab.h`, `linux/module.h`. 

## Control Flow
The visible control flow is intentionally useful to semantic matching: `if` x43, `for` x11, `while` x5, `return` x20.

## Dependencies
Includes tie the file to kernel or C runtime conventions when present. Most demos tolerate unresolved identifiers because Coccinelle often consumes them as parser or matcher inputs rather than as fully linked executables.

## Integration Points
These demo files are external workloads for showcasing semantic-patch behavior. They are not core implementation modules but they are valuable as realistic or minimal examples that exercise parsing and matching rules.

## Risks
Demo files are narrow by design. They can miss surrounding-program effects, and older borrowed workloads may also reflect historical APIs that no longer mirror modern codebases.

## Test/Build Signals
The useful signal is whether the intended parser or semantic-patch demo produces stable matches or transformations on this input.

# Research: sources/coccinelle/demos/demo_rule9/nsp_cs.c

## Purpose
Provides a realistic PCMCIA SCSI driver excerpt for demo rule 9, with module parameters, host templates, and queueing logic.

## Important APIs/Data Structures
declared types: `scsi_info_t`, `Scsi_Host`, `proc_dir_entry`, `scatterlist`, `nsp_sync_table`, `pt_regs` functions/call targets: `MODULE_AUTHOR`, `MODULE_DESCRIPTION`, `MODULE_SUPPORTED_DEVICE`, `MODULE_LICENSE`, `MODULE_PARM`, `MODULE_PARM_DESC`, `DEBUG`, `printk`, `KERNEL_VERSION`, `bits` includes: `pcmcia/config.h`, `pcmcia/k_compat.h`, `linux/module.h`, `linux/kernel.h`, `linux/init.h`, `linux/sched.h`, `linux/slab.h`, `linux/string.h`. 

## Control Flow
The visible control flow is intentionally useful to semantic matching: `if` x116, `for` x11, `while` x9, `switch` x7, `return` x56.

## Dependencies
Includes tie the file to kernel or C runtime conventions when present. Most demos tolerate unresolved identifiers because Coccinelle often consumes them as parser or matcher inputs rather than as fully linked executables.

## Integration Points
These demo files are external workloads for showcasing semantic-patch behavior. They are not core implementation modules but they are valuable as realistic or minimal examples that exercise parsing and matching rules.

## Risks
Demo files are narrow by design. They can miss surrounding-program effects, and older borrowed workloads may also reflect historical APIs that no longer mirror modern codebases.

## Test/Build Signals
The useful signal is whether the intended parser or semantic-patch demo produces stable matches or transformations on this input.

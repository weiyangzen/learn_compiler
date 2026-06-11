# Research: sources/bpf-next/drivers/input/serio/i8042-sparcio.h

Source group: `group-002030-a54bcca40d14`
Grouped report: `Docs/researches/groups/group-002030-a54bcca40d14_research.md`

## `sources/bpf-next/drivers/input/serio/i8042-sparcio.h`
Purpose: SPARC platform backend for i8042, either via Open Firmware platform-device discovery or hardcoded JavaStation values.  
Important symbols/configuration: mutable IRQ globals, `kbd_iobase`, OF child-name matching for `"kb_ps2"/"keyboard"` and `"kdmouse"/"mouse"`, `i8042_is_mr_coffee()` JavaStation detection.  
Dependencies/integration: included by `i8042.h` on `CONFIG_SPARC`; depends on OF/platform APIs and sets `I8042_RESET_ALWAYS`.  
Risks/study notes: probe success depends on OF tree naming conventions; partial initialization is possible if one child is found and the other is not, with cleanup handled manually; this header is a full mini-driver embedded into the i8042 backend layer.

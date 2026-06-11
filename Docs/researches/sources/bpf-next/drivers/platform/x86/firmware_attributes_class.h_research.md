# Research: sources/bpf-next/drivers/platform/x86/firmware_attributes_class.h

Source group: `group-003083-45c2ee515341`
Grouped report: `Docs/researches/groups/group-003083-45c2ee515341_research.md`

## `sources/bpf-next/drivers/platform/x86/firmware_attributes_class.h`
Purpose: declaration header for the shared firmware-attributes class. Important symbol is `extern const struct class firmware_attributes_class;`. Integration role: lets platform drivers create class devices without redefining the class object. Study note: this header is stable glue; no policy or helper code lives here.

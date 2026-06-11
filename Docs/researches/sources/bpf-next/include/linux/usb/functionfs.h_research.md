# Research: sources/bpf-next/include/linux/usb/functionfs.h

Source group: `group-003820-e9cb1968c80b`
Grouped report: `Docs/researches/groups/group-003820-e9cb1968c80b_research.md`

## `sources/bpf-next/include/linux/usb/functionfs.h`
Purpose: thin kernel include wrapper for FunctionFS UAPI definitions. Important content is just the include of `uapi/linux/usb/functionfs.h`. Integration role is exposing those constants/types to kernel code without duplicating definitions. Study note: no kernel-only abstractions are added here.

# Research: sources/bpf-next/include/uapi/linux/usb/video.h

Source group: `group-003882-36b6e683c50c`
Grouped report: `Docs/researches/groups/group-003882-36b6e683c50c_research.md`

## `sources/bpf-next/include/uapi/linux/usb/video.h`
USB Video Class descriptor/control header. It defines UVC subclass/subtype/request/control-selector constants, packed descriptors for VC/VS entities, probe/commit control struct, format/frame descriptors for uncompressed/MJPEG/frame-based payloads, and declaration/size macros for variable-length descriptors. It depends on `<linux/types.h>` and integrates with UVC device/gadget descriptor parsing and control negotiation. Risks are heavy descriptor variability, packed flexible arrays, and the need to distinguish related but different control/format namespaces correctly.

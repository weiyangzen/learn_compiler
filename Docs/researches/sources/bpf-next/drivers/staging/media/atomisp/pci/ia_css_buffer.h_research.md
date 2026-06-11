# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_buffer.h

Source group: `group-003324-0b28a77076c5`
Grouped report: `Docs/researches/groups/group-003324-0b28a77076c5_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_buffer.h`
Defines the generic buffer container used for queueing between host and ISP/SP. Important pieces are `enum ia_css_buffer_type`, `struct ia_css_buffer` with typed payload union, `driver_cookie`, timing fields, and `ia_css_dequeue_param_buffers()`. Integration role is cross-subsystem buffer transport; risk is that consumers must strictly match `type` to the active union member.

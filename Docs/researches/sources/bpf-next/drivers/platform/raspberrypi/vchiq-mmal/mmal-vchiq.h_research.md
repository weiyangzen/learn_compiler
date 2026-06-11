# Research: sources/bpf-next/drivers/platform/raspberrypi/vchiq-mmal/mmal-vchiq.h

Source group: `group-003076-9c36fd77d95d`
Grouped report: `Docs/researches/groups/group-003076-9c36fd77d95d_research.md`

## `sources/bpf-next/drivers/platform/raspberrypi/vchiq-mmal/mmal-vchiq.h`
- Purpose: public internal header for the MMAL-over-VCHIQ host interface implemented in `mmal-vchiq.c`.
- Important types: `struct vchiq_mmal_port`, `struct vchiq_mmal_component`, `struct vchiq_mmal_port_buffer`, callback type `vchiq_mmal_buffer_cb`, and stream-type enum `vchiq_mmal_es_type`.
- Configuration/constants: `MAX_PORT_COUNT` bounds per-component port arrays; `MMAL_FORMAT_EXTRADATA_MAX_SIZE` caps inline format extradata copied into protocol messages.
- Dependencies: includes `mmal-common.h` and `mmal-msg-format.h`; the `format` and `es` fields are directly mirrored into protocol payloads.
- Integration role: defines the state that higher driver code manipulates and the exported entry points for instance init/finalize, component/port management, format/parameter operations, tunneling, version queries, and buffer lifecycle.
- Risks/study notes: `MAX_PORT_COUNT` is a hard structural limit while firmware-reported counts are dynamic; buffer callback ownership and `buffers_with_vpu` accounting are important for teardown correctness.

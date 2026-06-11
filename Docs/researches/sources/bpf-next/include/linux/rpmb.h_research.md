# Research: sources/bpf-next/include/linux/rpmb.h

Source group: `group-003808-17c3880adc80`
Grouped report: `Docs/researches/groups/group-003808-17c3880adc80_research.md`

## `sources/bpf-next/include/linux/rpmb.h`
Purpose: public interface for Replay Protected Memory Block devices, including transport description, device objects, and frame format. Important symbols: `enum rpmb_type`, `struct rpmb_descr`, `struct rpmb_dev`, `struct rpmb_frame`, request constants like `RPMB_WRITE_DATA`, and registration/routing helpers.
Dependencies/integration: binds block-storage-backed secure partitions to generic kernel consumers via `struct device`, with config stubs under `CONFIG_RPMB`. Risks/study notes: `struct rpmb_frame` is wire-format sensitive with big-endian fields and fixed sizes; `route_frames` is the main trust boundary and must preserve request/response lengths exactly.

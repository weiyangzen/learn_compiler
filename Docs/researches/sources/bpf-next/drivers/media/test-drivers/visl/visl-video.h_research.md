# Research: sources/bpf-next/drivers/media/test-drivers/visl/visl-video.h

Source group: `group-002236-23487267c2c7`
Grouped report: `Docs/researches/groups/group-002236-23487267c2c7_research.md`

## `sources/bpf-next/drivers/media/test-drivers/visl/visl-video.h`
- Purpose: small public interface for VISL’s video-side logic.
- Important symbols/config: extern declarations for `visl_ioctl_ops`, all codec control-set descriptors, `visl_queue_init`, `visl_set_default_format`, `visl_request_validate`.
- Dependencies/integration/risk: bridges `visl-core.c` and `visl-video.c`. Study note: this header is the minimal contract for queue/ioctl setup; almost all actual policy still lives in the `.c` file.

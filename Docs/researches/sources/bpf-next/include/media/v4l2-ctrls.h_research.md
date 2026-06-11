# Research: sources/bpf-next/include/media/v4l2-ctrls.h

Source group: `group-003828-587113e91beb`
Grouped report: `Docs/researches/groups/group-003828-587113e91beb_research.md`

## `sources/bpf-next/include/media/v4l2-ctrls.h`
- Purpose/integration: core V4L2 control framework API. It defines the control object model (`v4l2_ctrl`, `v4l2_ctrl_handler`, `v4l2_ctrl_ref`, `v4l2_ctrl_config`), driver callbacks, helper constructors, ioctl helpers, event/request plumbing, and lock-wrapped setters/getters used by drivers and subdevs.
- Key symbols/deps: `union v4l2_ctrl_ptr` is the typed payload bridge for scalar, string, array, and codec/stateless compound controls; `v4l2_ctrl_ops` handles runtime get/try/set, while `v4l2_ctrl_type_ops` abstracts per-type compare/init/validate/log. Depends on `videodev2.h`, `linux/list.h`, `linux/mutex.h`, and `media-request.h`; many APIs also touch `v4l2_fh`, `video_device`, events, media requests, and firmware-node properties.
- Risks/study notes: this header is concurrency-heavy and stateful. Many helpers explicitly require the handler lock already held vs. take it internally; misuse inside `s_ctrl`/`g_volatile_ctrl` can deadlock. Array/dynamic-array/request state (`p_array`, `p_req`, `new_elems`) and cluster semantics (`is_auto`, `manual_mode_value`, volatile/manual switching) are the main complexity hotspots.

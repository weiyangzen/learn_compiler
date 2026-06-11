# Research: sources/bpf-next/include/media/v4l2-fh.h

Source group: `group-003828-587113e91beb`
Grouped report: `Docs/researches/groups/group-003828-587113e91beb_research.md`

## `sources/bpf-next/include/media/v4l2-fh.h`
- Purpose/integration: mandatory per-open-file V4L2 handle abstraction. It stores per-fd priority, control handler pointer, event subscription queues, and optional mem2mem context, and provides the standard open/add/del/exit/release lifecycle hooks.
- Key symbols/deps: `struct v4l2_fh` ties together `video_device`, `v4l2_ctrl_handler`, wait queue/event lists, and `v4l2_m2m_ctx`; `file_to_v4l2_fh()` and `v4l2_fh_is_singular_file()` are convenience wrappers. Depends on `fs.h`, lists, and `videodev2.h`.
- Risks/study notes: drivers using `v4l2_fh` must consistently pair `init`+`add` and `del`+`exit`, or event/control state leaks across closes. The header exposes that `private_data` ownership belongs to the framework; direct driver overloading would break helper assumptions.

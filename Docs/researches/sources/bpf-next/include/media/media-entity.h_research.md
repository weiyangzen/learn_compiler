# Research: sources/bpf-next/include/media/media-entity.h

Source group: `group-003827-f3ba2419a048`
Grouped report: `Docs/researches/groups/group-003827-f3ba2419a048_research.md`

## `sources/bpf-next/include/media/media-entity.h`
Purpose: the main media-graph model: graph object IDs, entities, pads, links, interfaces, pipelines, iterators, and all helper APIs to build/traverse/configure graphs. Important structures include `media_gobj`, `media_entity`, `media_pad`, `media_link`, `media_pipeline`, and `media_entity_operations`.  
Dependencies/integration: this is foundational to the media-controller subsystem and interacts with `media_device`, V4L2 subdev/video-device embedding, fwnodes, and userspace graph ABI flags. Risk/study note: many helpers assume correct registration order and locking; object IDs pack type bits into IDs, and several APIs are deprecated but still exposed for compatibility.

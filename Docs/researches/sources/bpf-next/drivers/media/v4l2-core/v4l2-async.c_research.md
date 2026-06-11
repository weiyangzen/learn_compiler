# Research: sources/bpf-next/drivers/media/v4l2-core/v4l2-async.c

Source group: `group-002270-5c21896a6431`
Grouped report: `Docs/researches/groups/group-002270-5c21896a6431_research.md`

## `sources/bpf-next/drivers/media/v4l2-core/v4l2-async.c`
Purpose: implements the V4L2 asynchronous notifier/subdevice registration framework. Important symbols are notifier callbacks (`v4l2_async_nf_call_*`), matchers for I2C and fwnode descriptors, the global `subdev_list`/`notifier_list` guarded by `list_lock`, registration flows (`__v4l2_async_nf_register()`, `__v4l2_async_register_subdev()`), unbind/cleanup paths, and debugfs exposure of pending matches. Dependencies include fwnode graph APIs, I2C, V4L2 device/subdev abstractions, media ancillary links, and debugfs; `CONFIG_MEDIA_CONTROLLER` changes ancillary-link behavior. Integration role: this is the core plumbing that lets bridge drivers declare expected remote subdevices and complete device graphs later when sensors/lenses/flash blocks register. Risks/study notes: correctness depends on list transitions between waiting/done/subdev ownership, duplicate-match rejection across all notifiers, parent/child notifier completion ordering, and careful unwind when `bound()` or `complete()` callbacks fail.

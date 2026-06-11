# Research: sources/bpf-next/tools/usb/ffs-test.c

Source group: `group-004680-51329fb491e3`
Grouped report: `Docs/researches/groups/group-004680-51329fb491e3_research.md`

## `sources/bpf-next/tools/usb/ffs-test.c`
**Purpose:** standalone FunctionFS test gadget exercising ep0/events plus bulk IN/OUT endpoints. **Important symbols:** static `descriptors`/`strings` blobs, `descs_to_legacy()` v2-to-legacy fallback, `threads[]` for `ep0`/`ep1`/`ep2`, pattern handlers `fill_in_buf()` and `empty_out_buf()`. **Dependencies/integration:** uses `functionfs.h`, raw endpoint files (`ep0`, `ep1`, `ep2`), pthreads, and FunctionFS FIFO ioctls. **Risks/study notes:** `legacy_descriptors = argc > 2 && !strcmp(argv[1], "-l")` likely misses the simple `ffs-test -l` case; write/read wrappers do not handle partial I/O; event handling is diagnostic only and setup requests are printed, not answered.

# Research: sources/bpf-next/include/linux/fwctl.h

Source group: `group-003759-1234ac02f2b3`
Grouped report: `Docs/researches/groups/group-003759-1234ac02f2b3_research.md`

## `sources/bpf-next/include/linux/fwctl.h`
Purpose: userspace firmware-control character-device framework for drivers exposing typed FW RPC/info interfaces. Key symbols/configuration: `struct fwctl_ops`, `fwctl_device`, `fwctl_uctx`, allocation macro `fwctl_alloc_device()`, register/unregister APIs, and `DEFINE_FREE(fwctl, ...)` cleanup helper. Dependencies/integration: integrates with `struct device`, `cdev`, per-open user contexts, uAPI `fwctl/fwctl.h`, and unregister synchronization via `registration_lock`. Risks/study notes: comments emphasize that unregister waits for executing ops to finish, so long-running driver callbacks block hot-unplug/module unload; ownership/layout rules for embedded driver structs matter.

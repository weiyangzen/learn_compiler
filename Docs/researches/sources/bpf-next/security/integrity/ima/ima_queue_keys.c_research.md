# Research: sources/bpf-next/security/integrity/ima/ima_queue_keys.c

Source group: `group-004195-fc0b389122d2`
Grouped report: `Docs/researches/groups/group-004195-fc0b389122d2_research.md`

## `sources/bpf-next/security/integrity/ima/ima_queue_keys.c`
- Defers key measurements until policy is ready, then drains or discards the queue.
- Core state is `ima_process_keys`, protected `ima_keys` list, and a delayed work item that expires after `ima_key_queue_timeout` (5 minutes) if no custom policy arrives.
- `ima_queue_key()` copies payload and keyring name into `ima_key_entry`; `ima_process_queued_keys()` flips the subsystem into immediate-processing mode and either measures queued keys or frees them if the timer expired.
- Integration role: this prevents early boot key additions from being measured under the wrong policy before a custom IMA policy is loaded.
- Risks/study notes: after the timeout, queued keys are dropped rather than measured; queueing uses copied payload bytes, so memory pressure or large key material can matter during early boot.

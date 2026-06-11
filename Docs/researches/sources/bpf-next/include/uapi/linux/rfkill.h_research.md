# Research: sources/bpf-next/include/uapi/linux/rfkill.h

Source group: `group-003879-88d93267ab35`
Grouped report: `Docs/researches/groups/group-003879-88d93267ab35_research.md`

## `sources/bpf-next/include/uapi/linux/rfkill.h`
- Purpose/integration: `/dev/rfkill` userspace event/control ABI plus the newer opt-in extended-event format.
- Key symbols/deps: depends on `linux/types.h`; defines rfkill states, device types, operation enums, hard-block reasons, packed `struct rfkill_event`, `struct rfkill_event_ext`, and ioctls `RFKILL_IOCTL_NOINPUT` / `RFKILL_IOCTL_MAX_SIZE`.
- Risks/study notes: the long extensibility comment is the key study item: old transparent struct extension failed in practice, so extended messages now require explicit ioctl opt-in and tolerant short-read/short-write behavior.

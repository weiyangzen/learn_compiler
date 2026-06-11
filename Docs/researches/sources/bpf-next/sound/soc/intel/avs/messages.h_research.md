# Research: sources/bpf-next/sound/soc/intel/avs/messages.h

Source group: `group-004359-2087305650ab`
Grouped report: `Docs/researches/groups/group-004359-2087305650ab_research.md`

## `sources/bpf-next/sound/soc/intel/avs/messages.h`
- Purpose: ABI/header definition for AVS IPC message formats, runtime parameter IDs, module UUIDs, audio/config structs, and exported helper prototypes.
- Important symbols: packed unions `avs_global_msg`, `avs_module_msg`, `avs_reply_msg`, `avs_notify_msg`; request-construction macros `AVS_GLOBAL_REQUEST`, `AVS_MODULE_REQUEST`, `AVS_NOTIFICATION`; `AVS_MAILBOX_SIZE` fixed at 4 KiB.
- Configuration: defines base-firmware TLV parameter enums, hardware/firmware config structs, module entry metadata, audio-format and module-config payload structs, plus probe/copier/peakvol runtime payloads.
- Dependencies: kernel bitfield packing, `guid_t`, `struct_size`, `DECLARE_FLEX_ARRAY`, and many consumers across `messages.c`, path setup, probes, and topology parsing.
- Integration role: the file is the contract between driver-side C code and DSP firmware wire layout; the many `static_assert`s protect binary compatibility.
- Risks/study notes: bitfield layouts are architecture-sensitive, so the explicit `__packed` plus size assertions matter; several flexible-array and packed payload types are reused directly as firmware mailboxes, so alignment/length assumptions are critical; helper `avs_module_entry_is_loaded()` encodes builtin-vs-loadable semantics used by module/resource management.

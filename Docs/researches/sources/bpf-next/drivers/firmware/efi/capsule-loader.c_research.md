# Research: sources/bpf-next/drivers/firmware/efi/capsule-loader.c

Source group: `group-001295-769f412f61fb`
Grouped report: `Docs/researches/groups/group-001295-769f412f61fb_research.md`

## `sources/bpf-next/drivers/firmware/efi/capsule-loader.c`
- Purpose: userspace-facing `/dev/efi_capsule_loader` misc device that accepts streamed capsule binaries and submits them to firmware.
- Important symbols: `struct capsule_info` usage, `efi_capsule_write()`, `efi_capsule_setup_info()` (`__weak` override point), `efi_capsule_submit_update()`, `efi_free_all_buff_pages()`.
- Dependencies: runtime services must be enabled; uses page allocation/kmap, `efi_capsule_supported()`, and `efi_capsule_update()` from `capsule.c`.
- Integration role: upload path from userspace to firmware capsule runtime service, with platform override hook for non-standard capsule headers.
- Risks: state machine is strict and intentionally becomes permanently `-EIO` after an error until close/reopen. Partial uploads are discarded on release. Pointer math around first-page header accumulation (`kbuff - cap_info->count`) is worth close review.

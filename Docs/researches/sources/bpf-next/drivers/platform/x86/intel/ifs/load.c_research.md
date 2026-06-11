# Research: sources/bpf-next/drivers/platform/x86/intel/ifs/load.c

Source group: `group-003085-52ffbf5d548d`
Grouped report: `Docs/researches/groups/group-003085-52ffbf5d548d_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/ifs/load.c`
- Purpose: firmware-image loader and authentication pipeline for IFS/SBAF test content.
- Important symbols: metadata search `find_meta_data()`, generation-aware copy/auth paths, `validate_ifs_metadata()`, `ifs_load_firmware()`.
- Dependencies/integration: firmware loader, Intel microcode parsing/sanity helpers, MSR writes for hash/chunk authentication, per-package scheduling for gen0 via work/completion.
- Risks/study notes: multiple global pointers (`ifs_header_ptr`, `ifs_hash_ptr`, `ifs_test_image_ptr`) mean serialization matters; generation 2 path retries authentication on interrupt error 5 and invalidates prior stride state before reloading.

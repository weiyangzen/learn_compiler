# Research: sources/bpf-next/include/linux/earlycpio.h

Source group: `group-003754-0cf58de50e75`
Grouped report: `Docs/researches/groups/group-003754-0cf58de50e75_research.md`

## `sources/bpf-next/include/linux/earlycpio.h`
Small early-boot CPIO lookup header defining `struct cpio_data` and `find_cpio_data()`. Integration role is early initramfs/embedded archive parsing before richer filesystem infrastructure exists. Risk/study note: `MAX_CPIO_FILE_NAME` is only 18 bytes, so the returned inline name buffer is intentionally short and probably not a full pathname store.

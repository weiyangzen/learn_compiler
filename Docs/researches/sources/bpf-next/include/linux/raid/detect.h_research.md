# Research: sources/bpf-next/include/linux/raid/detect.h

Source group: `group-003805-3c762ffb6997`
Grouped report: `Docs/researches/groups/group-003805-3c762ffb6997_research.md`

## `sources/bpf-next/include/linux/raid/detect.h`
Tiny MD RAID autodetection interface used during setup/boot probing. `md_autodetect_dev()` is always declared, while `md_run_setup()` becomes a no-op without `CONFIG_BLK_DEV_MD`; the main integration note is that callers must tolerate the config-off stub.

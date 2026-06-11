# Research: sources/bpf-next/tools/hv/hv_vss_daemon.c

Source group: `group-004418-55b691e52b68`
Grouped report: `Docs/researches/groups/group-004418-55b691e52b68_research.md`

## `sources/bpf-next/tools/hv/hv_vss_daemon.c`
- Hyper-V Volume Shadow Copy Service guest agent. It registers with `/dev/vmbus/hv_vss`, negotiates kernel module version, and services `FREEZE`, `THAW`, and `HOT_BACKUP` operations by freezing/thawing local filesystems.
- Important symbols: `vss_do_freeze()`, `is_dev_loop()`, `vss_operate()`, `fs_frozen`, and the handshake/reopen loop in `main()`. Dependencies are `/proc/mounts`, `/sys/dev/block`, `FIFREEZE/FITHAW`, and `linux/hyperv.h`.
- Risks/study notes: the file is careful not to syslog inside the actual freeze path to avoid disk writes on frozen filesystems. It skips read-only, `vfat`, and loop-backed mounts, and it thaws everything on error before logging.

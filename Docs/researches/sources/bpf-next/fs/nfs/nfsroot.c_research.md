# Research: sources/bpf-next/fs/nfs/nfsroot.c

Source group: `group-003614-cde3434e5fcc`
Grouped report: `Docs/researches/groups/group-003614-cde3434e5fcc_research.md`

## `sources/bpf-next/fs/nfs/nfsroot.c`
Purpose: prepares the device string and mount options needed to mount the root filesystem over NFS during early boot, using kernel command line values plus IP autoconfiguration/DHCP state.

Important symbols/configuration:
- Default path and options are defined by `NFS_ROOT` and `NFS_DEF_OPTIONS`; protocol version default depends on `CONFIG_NFS_V2`/`CONFIG_NFS_V3`, otherwise NFSv4.
- Boot-time state lives in `__initdata` buffers: `nfs_root_parms`, `nfs_root_options`, `servaddr`, `nfs_export_path`, `nfs_root_device`.
- `__setup("nfsroot=", nfs_root_setup)` parses `nfsroot=[<server-ip>:]<root-dir>[,<nfs-options>]`; `nfsrootdebug` toggles debug flags under `NFS_DEBUG`.
- Parsing/build helpers: `root_nfs_copy`, `root_nfs_cat`, `root_nfs_parse_options`, `root_nfs_data`.
- Public entrypoint `nfs_root_data()` validates `root_server_addr`, finalizes strings, and returns pointers for the mount code.

Dependencies/integration role:
- Depends on IP autoconfig globals from `net/ipconfig.h` such as `root_server_addr`, `root_server_path`, and on `root_nfs_parse_addr()` from NFS internals.
- Uses `utsname()->nodename` as the `%s` substitution source for export paths, relying on prior IP/hostname setup by ipconfig.
- Sets `ROOT_DEV = Root_NFS`, so this hooks into the generic root mount path rather than issuing mounts directly.

Risks:
- Fixed-size early-boot buffers mean option/device strings can overflow logical limits; code handles this by truncation or returning `-1`, but behavior depends on command-line size and DHCP data.
- Mandatory `"nolock,addr=%pI4"` options are appended last to override earlier options; that is deliberate but easy to overlook when debugging mount failures.
- `sprintf(nfs_root_parms, NFS_ROOT, line)` treats the user token as a format substitution only because `NFS_ROOT` is the format string; safe here, but worth noticing.
- Behavior is tightly coupled to boot ordering: no valid `servaddr` or no IP-configured `nodename` means NFS root setup fails.

Study notes:
- The core flow is `nfs_root_setup()` at boot parameter parse time, then `nfs_root_data()` later once DHCP/IP info exists.
- `root_server_path` from DHCP option 17 and `nfsroot=` cmdline are merged, with cmdline able to override/extend earlier data.
- This file is early-boot policy/config assembly, not the NFS protocol mount implementation itself.

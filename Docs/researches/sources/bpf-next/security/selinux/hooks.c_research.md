# Research: sources/bpf-next/security/selinux/hooks.c

Source group: `group-004200-b9ec141445a4`
Grouped report: `Docs/researches/groups/group-004200-b9ec141445a4_research.md`

## `sources/bpf-next/security/selinux/hooks.c`
- Purpose: the main SELinux LSM implementation file; it defines global state, boot parameter parsing, object-label initialization, permission helpers, and the full `security_hook_list` registration used by the kernel LSM framework.
- Important symbols/configuration: `selinux_state`, `selinux_secmark_refcount`, `selinux_hooks[]`, `selinux_blob_sizes`, `DEFINE_LSM(selinux)`, `selinux_init()`, `selinux_complete_init()`, and many `CONFIG_*` gates (`CONFIG_BPF_SYSCALL`, `CONFIG_NETFILTER`, `CONFIG_IO_URING`, `CONFIG_KEYS`, `CONFIG_SECURITY_INFINIBAND`, `CONFIG_SECURITY_NETWORK_XFRM`).
- Dependencies: heavy use of SELinux internals (`avc.h`, `objsec.h`, `netif.h`, `netnode.h`, `netport.h`, `ibpkey.h`, `netlabel.h`, `avc_ss.h`) plus VFS, networking, binder, IPC, BPF, IMA-adjacent policy state, and kernel LSM hook APIs.
- Integration role: this is the dispatch layer between kernel events and SELinux policy decisions. It converts kernel objects into SELinux classes/SIDs, calls `avc_has_perm*()` or security-server helpers, updates object blobs, and wires SELinux into mount, inode, file, task, socket, IPC, BPF, perf, io_uring, and netfilter paths.
- Notable mechanics: lazy inode labeling via `inode_doinit_with_dentry()`, mount-option parsing/validation via `selinux_add_opt()` and `selinux_set_mnt_opts()`, task-side directory AVC microcache in `task_security_struct`, socket class mapping in `socket_type_to_security_class()`, and exec transition handling in `selinux_bprm_creds_for_exec()`.
- Risks: very high change-surface; many policycap-dependent branches alter behavior at runtime, label initialization is intentionally racy then repaired under locks, and compile-time guardrails (`BUILD_BUG_ON`, `#error` for new caps/PF values) mean enum growth elsewhere must be synchronized here.
- Study notes: trace a few end-to-end paths rather than reading linearly: mount setup, inode label load from xattr/genfs, `execve` SID transition, `file_open`/`file_permission`, `socket_bind/connect/rcv_skb`, and BPF token enforcement.

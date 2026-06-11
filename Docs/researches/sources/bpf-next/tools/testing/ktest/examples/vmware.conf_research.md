# Research: sources/bpf-next/tools/testing/ktest/examples/vmware.conf

Source group: `group-004570-fe1b5b765bf7`
Grouped report: `Docs/researches/groups/group-004570-fe1b5b765bf7_research.md`

## `sources/bpf-next/tools/testing/ktest/examples/vmware.conf`
- Purpose: VMware-specific analogue of `kvm.conf`, using a named-pipe serial console and `vmrun` for power control.
- Important settings: `VMWARE_SERIAL_NAME`, `VMWARE_VM_NAME`, `VMWARE_VM_DIR`, `VMWARE_VM_BASE_DIR`, `CONSOLE = /usr/bin/ncat -U ...`, `VMWARE_HOST_TYPE`, `VMWARE_POWER_CYCLE = /usr/bin/vmrun -T ... reset ...`, plus the same guest-side `POST_INSTALL`/reboot timing controls as `kvm.conf`.
- Dependencies/integration: includes the same shared test files as `test.conf`; depends on `ncat`, `vmrun`, and correct VMware file naming.
- Risks: comments refer to `.kmx`, which is unusual compared with VMware’s more common `.vmx`; if literal, path assumptions may be wrong. The override comment still mentions `virsh`, indicating doc reuse rather than VMware-specific polish.
- Study notes: another concrete example of `DEFAULTS OVERRIDE` for virtualization-specific reboot semantics.

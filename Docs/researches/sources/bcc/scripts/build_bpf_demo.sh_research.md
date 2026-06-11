# Research: sources/bcc/scripts/build_bpf_demo.sh

Source group: `group-000071-c071ea93fe0d`
Grouped report: `Docs/researches/groups/group-000071-c071ea93fe0d_research.md`

## `sources/bcc/scripts/build_bpf_demo.sh`
Provisioning script for a libvirt/KVM VM used to build/demo BPF. It parses CLI options with `getopt`, renders a kickstart file through inline Ruby/ERB using variables like `PASSWORD`, `NAME`, `MIRROR`, and `GITHUB_ACCESS_TOKEN`, then calls `virt-install` with bridge/network/disk/serial-console options. Dependencies are `virt-install`, `virsh`, Ruby, libvirt paths, and a kickstart template. Risks are interactive cleanup on `EXIT`, privileged VM/image deletion, plaintext secret injection into rendered kickstarts, and old Fedora mirror defaults.

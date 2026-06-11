# Research: sources/bpf-next/tools/testing/selftests/wireguard/qemu/Makefile

Source group: `group-004675-c6e90f8a8779`
Grouped report: `Docs/researches/groups/group-004675-c6e90f8a8779_research.md`

## `sources/bpf-next/tools/testing/selftests/wireguard/qemu/Makefile`
- Purpose: cross-architecture build-and-run harness for booting a tiny kernel/initramfs under QEMU and executing `netns.sh` inside it.
- Important symbols/config: parameterized `ARCH`, `CHOST`, `QEMU_ARCH`, `KERNEL_ARCH`, `QEMU_MACHINE`, `KERNEL_BZIMAGE`; download macros `tar_download`/`file_download`; initramfs spec target `init-cpio-spec.txt`; `qemu` target checks for `success` in the result chardev.
- Dependencies: kernel source tree, musl cross toolchains, QEMU, `wget`, `sha256sum`, `flock`, and source tarballs for `iperf`, `bash`, `iproute2`, `iptables`, `nmap/ncat`, `iputils`, `wireguard-tools`.
- Integration role: assembles a reproducible guest image with just enough userspace to run `../netns.sh`; also exports kernel headers into the toolchain sysroot for userspace builds.
- Risks: architecture matrix is large and manual; many build steps patch upstream tarballs with `sed`; remote downloads and fixed hashes make this sensitive to mirror availability; QEMU success signaling depends on kernel cmdline `wg.success=` handling by `init.c`.
- Study notes: the initramfs contains static-ish minimal binaries rather than distro packages; `DEBUG_KERNEL` switches alternate config and larger guest RAM.

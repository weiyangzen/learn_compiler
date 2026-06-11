# Research: sources/bpf-next/arch/s390/kvm/pci.c

Source group: `group-000873-bb6fb12a00f1`
Grouped report: `Docs/researches/groups/group-000873-bb6fb12a00f1_research.md`

## `sources/bpf-next/arch/s390/kvm/pci.c`
- Purpose: implements s390 KVM PCI passthrough support, especially adapter event notification (AEN) forwarding and interpreted PCI device registration to a guest.
- Important symbols: global `aift` state; AEN init/teardown (`kvm_s390_pci_aen_init`, `kvm_s390_pci_aen_exit`, `zpci_setup_aipb`, `zpci_reset_aipb`); per-device IRQ forwarding (`kvm_s390_pci_aif_enable/disable`, `kvm_zpci_set_airq`, `kvm_zpci_clear_airq`); KVM/device attachment (`kvm_s390_pci_register_kvm`, `kvm_s390_pci_unregister_kvm`, `kvm_s390_pci_zpci_op`).
- Dependencies: depends on generic KVM, s390 zPCI host interfaces (`zpci_*`, `airq_iv_*`, `SIC_*`), SCLP capability bits, `kvm-s390.h`, and local `pci.h`. It also relies on KVM memory translation/pinning (`gfn_to_hva`, `pin_user_pages_fast`) and GISC registration helpers not defined here.
- Integration role: bridges a host `zpci_dev` into a KVM guest by storing guest identity (`gisa`), managing guest-owned AIBV/AISB pages, rewriting guest FIB data to host-usable physical addresses, and registering host callbacks through `zpci_kvm_hook`.
- Risks: heavy lifetime/locking complexity. `aift_lock` and `gait_lock` protect different layers; guest pages are pinned and separately accounted against `locked_vm`/`pinned_vm`; partial failures must unpin and unaccount correctly. There is also subtle reuse of firmware-registered AEN state across KVM module reloads.
- Study notes: the core data flow is “guest userspace issues zpci op -> FIB fields are pinned/rebased -> GAITE/AIFT state is populated -> host CLP modify function call enables forwarding”. Read enable/disable as a pair; many correctness properties live in their rollback logic.

# Research: sources/bpf-next/rust/uapi/uapi_helper.h

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/rust/uapi/uapi_helper.h`
A bindgen aggregation header listing the UAPI headers that should become Rust bindings. It pulls in ioctl, DRM, binder, MDIO/MII, and ethtool headers, and its only real configuration rule is the “sorted alphabetically” maintenance convention. Integration-wise it defines the bindgen input surface for `rust/uapi`. Risk is ABI churn or accidental exposure changes whenever this include list is edited; study notes: this file controls scope more than behavior.

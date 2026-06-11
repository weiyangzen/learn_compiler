# Research: sources/bpf-next/include/linux/ceph/ceph_features.h

Source group: `group-003748-f9c6bba53dea`
Grouped report: `Docs/researches/groups/group-003748-f9c6bba53dea_research.md`

## `sources/bpf-next/include/linux/ceph/ceph_features.h`
Purpose: central Ceph feature-bit registry for protocol negotiation, with incarnation markers (`CEPH_FEATURE_INCARNATION_*`) to safely reuse bits across major releases. Key symbols are `DEFINE_CEPH_FEATURE*`, `CEPH_HAVE_FEATURE`, and the default masks (`CEPH_FEATURES_SUPPORTED_DEFAULT`, `...REQUIRED_DEFAULT`); integration role is to let client/server code advertise and test compatible wire features, with major risk around overlapping/reused bits, retired/deprecated aliases, and maintenance errors like the visible `LUNINOUS` typo.

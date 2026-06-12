# Research: sources/gcc/include/hsa_ext_image.h

## Purpose
This header defines the HSA image and sampler extension ABI. It describes the status codes, geometry and format enums, image and sampler descriptors, lifecycle APIs, memory-layout queries, import and export operations, and extension function-pointer tables needed to work with HSA images across agents.

## Important APIs/data structures
- Extension status and agent-info constants:
  - `HSA_EXT_STATUS_ERROR_IMAGE_FORMAT_UNSUPPORTED`
  - `HSA_EXT_STATUS_ERROR_IMAGE_SIZE_UNSUPPORTED`
  - `HSA_EXT_STATUS_ERROR_IMAGE_PITCH_UNSUPPORTED`
  - `HSA_EXT_STATUS_ERROR_SAMPLER_DESCRIPTOR_UNSUPPORTED`
  - `HSA_EXT_AGENT_INFO_IMAGE_*` and sampler/image-handle limits
- Core handles and descriptors:
  - `hsa_ext_image_t`
  - `hsa_ext_image_descriptor_t`
  - `hsa_ext_image_format_t`
  - `hsa_ext_image_data_info_t`
  - `hsa_ext_image_region_t`
  - `hsa_ext_sampler_t`
  - `hsa_ext_sampler_descriptor_t`
- Classification enums:
  - `hsa_ext_image_geometry_t`
  - `hsa_ext_image_channel_type_t`
  - `hsa_ext_image_channel_order_t`
  - `hsa_ext_image_capability_t`
  - `hsa_ext_image_data_layout_t`
  - sampler addressing, coordinate, and filter mode enums
- Capability and layout query APIs:
  - `hsa_ext_image_get_capability`
  - `hsa_ext_image_get_capability_with_layout`
  - `hsa_ext_image_data_get_info`
  - `hsa_ext_image_data_get_info_with_layout`
- Lifecycle and data movement APIs:
  - `hsa_ext_image_create`
  - `hsa_ext_image_create_with_layout`
  - `hsa_ext_image_destroy`
  - `hsa_ext_image_copy`
  - `hsa_ext_image_import`
  - `hsa_ext_image_export`
  - `hsa_ext_image_clear`
  - `hsa_ext_sampler_create`
  - `hsa_ext_sampler_destroy`
- Extension dispatch tables:
  - `hsa_ext_images_1_00_pfn_t`
  - `hsa_ext_images_1_pfn_t`

## Control flow
The header implies a staged workflow. Clients first query what an agent supports using `hsa_ext_image_get_capability` or its explicit-layout variant. They then derive size and alignment requirements through `hsa_ext_image_data_get_info` or `...with_layout`, allocate backing storage externally, and create an image handle with matching descriptor, permissions, and layout assumptions. Once created, the image can be populated or transformed through `import`, `export`, `copy`, and `clear`, and later destroyed independently of its backing memory. Samplers follow a simpler create/destroy lifecycle. The two PFN tables mirror the direct APIs and enable dynamic extension-table retrieval through HSA runtime mechanisms.

## Dependencies
- Includes `hsa.h` and reuses base HSA types such as `hsa_agent_t`, `hsa_status_t`, `hsa_access_permission_t`, and `hsa_dim3_t`.
- Uses `HSA_API_IMPORT` or `HSA_API_EXPORT` depending on `HSA_EXPORT_IMAGES`, making symbol visibility part of the build contract.
- Wrapped in `extern "C"` for C++ consumers.
- The comments repeatedly reference HSAIL and the HSA Programming Reference Manual, so semantic interpretation depends on the broader HSA specification even though this file is the ABI boundary.

## Integration points
This header integrates image-capable agents with runtime-managed image handles and optional dynamic extension discovery. It is the contract consumers must follow when matching image descriptors, permissions, and explicit linear layout constraints across agents. The function-pointer tables are important integration points for code that loads extension entrypoints at runtime rather than linking against direct symbols.

## Risks
- Many operations explicitly state undefined behavior for out-of-bounds regions, overlapping source and destination storage, mismatched formats, or invalid pitch choices.
- Image handles are only unique within an agent, so cross-agent handle comparison is unsafe.
- Opaque and explicit layouts have different compatibility rules; mixing them incorrectly can invalidate sharing assumptions.
- Backing image memory lifetime is owned by the application, not the runtime, which creates easy lifetime bugs.
- The file carries versioned PFN tables, so consumers must keep direct calls and extension-table usage aligned with the runtime's supported major version.

## Test/build signals
Build-time signals include the `HSA_API` import/export switch, the extension-version markers `hsa_ext_images_1_00` and `hsa_ext_images_1`, and the typed PFN tables that should match runtime-loaded extension tables exactly. Runtime correctness depends on capability-query and data-info calls succeeding before creation, which makes validation of that sequence a likely integration-test focus. The header itself contains no inline tests, so most failures would appear as compile-time type mismatches or runtime status-code errors.

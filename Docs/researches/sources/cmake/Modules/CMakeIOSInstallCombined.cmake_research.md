# Research: sources/cmake/Modules/CMakeIOSInstallCombined.cmake

## Purpose
This module provides post-install logic to merge device and simulator iOS binaries into a single fat output using `lipo`. It automates a two-SDK build-and-combine flow for targets that need one installed artifact spanning both associated Apple platforms.

## Important APIs/data structures
The public API is `ios_install_combined(target destination)`. Internal helpers include `_ios_install_combined_get_build_setting`, `_ios_install_combined_get_valid_archs`, `_ios_install_combined_prune_common_archs`, `_ios_install_combined_get_real_archs`, `_ios_install_combined_build`, `_ios_install_combined_remove_arch`, `_ios_install_combined_keep_archs`, and `_ios_install_combined_detect_associated_sdk`. Important state is passed through `CURRENT_TARGET`, `CURRENT_CONFIG`, `_lipo_path`, `PLATFORM_NAME`, and architecture lists for the current and corresponding SDKs.

## Control flow
The public function validates its inputs, locates `lipo` through `xcrun`, records the current target/config, and discovers the paired SDK by inspecting `SUPPORTED_PLATFORMS`. It then extracts valid architectures for the current and corresponding SDKs via `xcodebuild -showBuildSettings`, prunes overlapping architectures so the current SDK wins shared slices like `arm64`, triggers a build for the missing SDK, computes the built binary path from Xcode build settings, strips unexpected architectures from both inputs with `lipo -remove`, and finally runs `lipo -create` to overwrite the installed destination with a combined binary.

## Dependencies
The module depends on Apple/Xcode tools (`xcodebuild`, `xcrun`, `lipo`), correct environment variables like `PLATFORM_NAME` and sometimes `SUPPORTED_PLATFORMS`, plus a build tree where `cmake --build . --target ... --config ... -- -sdk <sdk>` is valid. It also relies on regular-expression parsing of Xcode build settings and `lipo -info` output.

## Integration points
Projects call `ios_install_combined` during install logic when they want one installed library or executable containing slices from both device and simulator SDKs. The helper integrates with Xcode-generated builds and with the existing installed artifact at `destination`, which it mutates in place.

## Risks
The implementation is tightly coupled to Xcode output formats, SDK naming conventions, and the existence of exactly one "corresponding" platform, so Apple toolchain changes can break it quickly. It also performs destructive in-place architecture removal and final overwrite of the installed file, which is correct for its goal but means partial failures can leave the destination artifact in a narrowed or inconsistent state.

## Test/build signals
Success is accompanied by `[iOS combined]` status messages, a successful paired-SDK build, and a final `Install done:` message for the destination. Common failures are fatal errors when build settings cannot be parsed, SDK/platform relationships are ambiguous, `lipo` output is unexpected, or the secondary build fails.

the `wildfly-channel` project relies on a GitHub action to create its release.

# Create a PR to prepare the release

The PR should only contain changes to the `.github/project.yml` file and specifies the version to release and the next version to set in the POM (with a trailing `-SNAPSHOT`.

This PR must be pushed to this repository. Pushing it to a fork will not create a release.

Once this PR is opened, it will check that it can be used to create a release.

Once merged, a GitHub action will update the Maven project and release them on JBoss Nexus.

# Close and release on Nexus

The GitHub action will deploy the release to Nexus. The corresponding staging repositories must be closed and released to make the release available in the JBoss Maven repository.

# Update GitHub release note

The GitHub action will create a tag corresponding to the release. We can then use GitHub UI to create release notes from this tag.
# PokeCode Wiki

PokeCode is a workspace for creating with AI on your Android phone. Bring your ideas, notes, prompts, conversations, and projects together, then use Chat, Terminal, and Preview to turn those ideas into something you can use.

[Download PokeCode](https://github.com/topoftree/PokeCodePublic/releases/latest) · [What's new](https://github.com/topoftree/PokeCodePublic/releases) · [Get help](https://github.com/topoftree/PokeCodePublic/issues)

This guide describes the features documented for [v0.1.6.9.2](https://github.com/topoftree/PokeCodePublic/releases/tag/v0.1.6.9.2). See the release notes for changes and known limitations in your version.

## Explore the features

- [Get started](#get-started)
- [Organize your ideas](#organize-your-ideas)
- [Prepare and send prompts](#prepare-and-send-prompts)
- [Work with AI in Chat](#work-with-ai-in-chat)
- [Use the embedded Terminal](#use-the-embedded-terminal)
- [Preview your work](#preview-your-work)
- [Manage phone file access](#manage-phone-file-access)
- [Keep work running with the screen off](#keep-work-running-with-the-screen-off)
- [Save, restore, and export](#save-restore-and-export)
- [Make the workspace your own](#make-the-workspace-your-own)
- [Get help and share ideas](#get-help-and-share-ideas)

## Get started

PokeCode supports Android 13 or later on ARM64 devices.

1. Download the APK from the [official release page](https://github.com/topoftree/PokeCodePublic/releases/latest) and follow its installation and verification instructions.
2. Open PokeCode, go to **Chat**, and select **Start initialization**.
3. Follow setup and complete the offered **Sign in**, **Device code**, or **API key** flow.
4. Create a Project, prepare a Note, or start a Chat conversation.

Setup needs an internet connection. AI features depend on the services, accounts, and models you use. If initialization is interrupted, you can resume it.

## Organize your ideas

### Notes, Blocks, and Subblocks

Use **Notes** to collect ideas, instructions, and reusable prompts. Divide a Note into **Blocks** and **Subblocks** to keep related information together and make individual tasks easier to manage.

- Edit content and use Cut/Paste as you organize it.
- Pin useful Notes and find content with search.
- Work with large Notes through progressive loading.
- Recover deleted Notes and Blocks from **Trash**.

### Projects, Categories, and Custom Templates

Group related work into **Projects** and organize your workspace with **Categories** and selectable icons. **Custom Templates** save common prompt instructions and version settings so you can reuse them for future work.

<table>
  <tr>
    <td align="center"><strong>Notes</strong><br><a href="https://github.com/topoftree/PokeCodePublic/blob/main/screenshots/06-notes.png"><img src="https://raw.githubusercontent.com/topoftree/PokeCodePublic/main/screenshots/06-notes.png" width="240" alt="PokeCode Notes showing note cards and content previews"></a></td>
    <td align="center"><strong>Blocks and Subblocks</strong><br><a href="https://github.com/topoftree/PokeCodePublic/blob/main/screenshots/04-note-blocks.png"><img src="https://raw.githubusercontent.com/topoftree/PokeCodePublic/main/screenshots/04-note-blocks.png" width="240" alt="PokeCode Note containing a Block and three Subblocks"></a></td>
  </tr>
</table>

## Prepare and send prompts

Build a prompt from your working Notes, then manage its submission through **Launcher**.

1. Write your goal and instructions in Blocks and Subblocks.
2. Send a Block individually, or link several Blocks into a versioned group.
3. Review the group in Launcher before sending.
4. Manage pending submissions with **Send now** or cancellation.
5. Revisit saved submissions in **Time Capsule** as you refine your next prompt.

Launcher also lets you select multiple Blocks to unlink while keeping their original Note content.

### Revisit your history with Time Capsule

Time Capsule keeps snapshots of previous submissions. Browse by date to see exactly what you sent, while your Notes stay available for further editing.

## Work with AI in Chat

Chat brings AI-assisted development into your project workflow.

- Follow responses as they stream in.
- Attach files to provide context.
- Explain an idea visually with the pen-and-eraser sketch editor.
- Answer interactive follow-up questions.
- Use task controls to manage ongoing work.
- Adjust the available model, reasoning, speed, and permission settings for each session.
- Follow session progress and accumulated working time through notifications.

Use Chat to describe what you want to make, review the result, and refine it through further conversation.

## Use the embedded Terminal

The embedded Terminal gives you a command-line workspace on your phone alongside your Notes and Chat. It supports Codex and GitHub sign-in, light and dark palettes, and resumable setup.

Terminal settings provide tools for updating the environment, checking development tools, and repairing dependencies. You can manage your development workflow without leaving PokeCode.

## Preview your work

Use **Preview** to view supported work within the current session.

| Feature | What you can do |
| --- | --- |
| Grouped entries | Browse supported HTML, Android Layout, and Compose previews. |
| Playback controls | Start, pause, resume, or stop a preview. |
| Error details | Open selectable **Details** when preparation fails, then use **Retry**. |
| Android App prompt Preview mode | Let the agent complete and verify changes, then wait for your explicit confirmation before building an APK. |

Android previews require the Project's development tools to be set up. Check the release notes for current preview limitations.

<table>
  <tr>
    <td align="center"><strong>Chat</strong><br><a href="https://github.com/topoftree/PokeCodePublic/blob/main/screenshots/01-chat.png"><img src="https://raw.githubusercontent.com/topoftree/PokeCodePublic/main/screenshots/01-chat.png" width="240" alt="PokeCode Chat with demo prompts"></a></td>
    <td align="center"><strong>Preview</strong><br><a href="https://github.com/topoftree/PokeCodePublic/blob/main/screenshots/05-preview.png"><img src="https://raw.githubusercontent.com/topoftree/PokeCodePublic/main/screenshots/05-preview.png" width="240" alt="PokeCode Preview with file selection and preview controls"></a></td>
  </tr>
</table>

[View the full screenshot gallery](https://github.com/topoftree/PokeCodePublic#screenshots).

## Manage phone file access

Choose **Settings → Terminal → File access** to select the access mode you need:

- **App sandbox only**
- **Selected phone files**
- **All phone files**

When a mode needs **Storage Helper**, PokeCode offers an **Install/Update** prompt and guides you through installation and Android's permission choices. Cancelling or failing setup keeps your previous mode.

## Keep work running with the screen off

The Terminal **wake lock** helps commands, builds, and AI tasks keep running while your screen is off.

Tap the **lock icon** in Terminal to toggle it. A highlighted closed lock means it is enabled, and starting a Terminal session enables it automatically. Your screen can still turn off normally.

Turn the wake lock off when work finishes to save battery. It has no app-imposed time limit, although Android's battery and background restrictions can still affect ongoing work.

## Save, restore, and export

| Feature | How it helps |
| --- | --- |
| **Back up** | Save selected categories through **Settings → Back up**. |
| **Restore** | Choose a backup ZIP through **Settings → Restore**, validate it, and select categories to restore. |
| **Run in background** | Continue supported backup and restore operations while navigating, with progress notifications and cancellation controls. |
| **Export Notes** | Save Notes as Word documents (`.docx`), UTF-8 text, or PDF. |
| **Trash** | Restore deleted Notes and Blocks. |

Restore replaces the selected categories in the destination app. Back up important content before updating, and follow the [update instructions](https://github.com/topoftree/PokeCodePublic#updating-pokecode) when moving from an older installation.

## Make the workspace your own

Choose a **light or dark theme**, select Category icons, and use reusable templates to keep your workspace familiar. Terminal also provides light and dark palettes.

## Get help and share ideas

Visit [GitHub Issues](https://github.com/topoftree/PokeCodePublic/issues) to search for an existing report or share feedback.

For a bug report, include the PokeCode version, Android version, device model, steps to reproduce, and what you expected to happen. Remove private information from screenshots and error messages before posting.

For a feature request, describe what you want to accomplish and what would make that task easier.

Follow [Releases](https://github.com/topoftree/PokeCodePublic/releases) for new versions, feature updates, and known limitations.
